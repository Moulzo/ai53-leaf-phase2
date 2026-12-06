# AI53 Phase 2 lab report
**Author:** Moulaye Cheikh Oumar KOUNTA

At each milestone, copy the observed results under **Checkpoint**, then answer the matching **Question** from the Lab Guide.

## Milestone 1 · Inspect the model handoff

### Checkpoint 1 · Evidence

- GitHub repository URL: https://github.com/Moulzo/ai53-leaf-phase2
- Expected model version: `phase1-reference-v1`
- Three class labels: `angular_leaf_spot`, `bean_rust`, `healthy`
- First pushed commit SHA: `cf0b9c80f6e7c6d8637ccca9c646907d14e49054`

### Question 1 · Explanation

Answer:
The model version identifies the trained model supplied with the project. It allows us to check that the correct model is being used by the API.

The Git SHA identifies an exact snapshot of the project, including its source code, configuration and supplied model. It allows us to trace which version of the project was used.


## Milestone 2 · Serve predictions with FastAPI

### Checkpoint 2 · Evidence

- Final API test count after TODO 1: `7 passed in 9.03s`
- Browser prediction JSON for `data/current/leaf-01.jpg` (`UNAVAILABLE` and the error shown if the page gives no prediction):

```json
{
  "label": "angular_leaf_spot",
  "confidence": 0.5016346573829651,
  "model_version": "phase1-reference-v1"
}
```

### Question 2 · Explanation

Answer:
The `/health` endpoint checks whether the API is running and responding.

The `/ready` endpoint also checks whether the model has been successfully loaded and is available for predictions. It returns the loaded model version.

The model version is included in the prediction response to identify which model produced the result. This helps with traceability and makes it possible to detect incorrect deployments.

## Milestone 3 · Run tests and build in GitHub Actions

### Checkpoint 3 · Evidence

- Local branch: main
- Local commit SHA: 319c588ae4bcd36b92d1ca56f366d3fd6caf2b48
- Local API test count: 7 passed in 8.64s
- Actions run source (`main`, `PULL REQUEST` or `UNAVAILABLE`): main
- Actions run URL: https://github.com/Moulzo/ai53-leaf-phase2/actions/runs/47661291791
- `tests` job status: PASS
- `docker-build` job status: PASS
- Container smoke result or first failed CI step:
```text
PASS GET /ready (model_version=phase1-reference-v1)
PASS GET /health
PASS POST /predict (label=angular_leaf_spot, model_version=phase1-reference-v1)
```

For the two job statuses, use `PASS`, `FAIL`, `PENDING`, `SKIPPED`, `CANCELLED` or `UNAVAILABLE`. Use `SKIPPED` when Actions shows that a job was skipped. Use `UNAVAILABLE` for missing CI evidence.

### Question 3 · Explanation

Answer:
The needs: tests instruction ensures that the Docker build job only runs after the API tests have passed successfully.

Checking the workflow on main after merging the pull request ensures that the final merged commit has been tested. This is important because this commit will be used for deployment.

## Milestone 4 · Verify a staging release

### Checkpoint 4 · Evidence

- Mode (`RENDER` or `LOCAL`): LOCAL
- Target URL: http://127.0.0.1:8000
- Tested commit SHA: 319c588ae4bcd36b92d1ca56f366d3fd6caf2b48
- Expected model version from Checkpoint 1: phase1-reference-v1
- Observed model version from `/ready` (`UNAVAILABLE` if it returned none): phase1-reference-v1
- Smoke check result (`PASS` or `FAIL`): PASS
- First error, if any: None
- Earlier Render attempt, if switching to local (URL if available and reason for switching): Not applicable. Local staging was selected directly.
- Smoke test output:

```text
PASS GET /ready (model_version=phase1-reference-v1)
PASS GET /health
PASS POST /predict (label=angular_leaf_spot, model_version=phase1-reference-v1)
```

### Question 4 · Explanation

Answer:
No, I would not approve the deployment.

Even if /health returns HTTP 200, an unexpected model version means that the service may be using the wrong model.

I would first check the deployed commit SHA, the model artifact and its version. I would then correct the deployment and run the smoke test again before approving the release.

## Milestone 5 · Compare input distributions

### Checkpoint 5 · Evidence

Fill each row from its own `summary.json`. Use the file from the CURRENT report for the first row and the file from the SHIFTED report for the second. In both files, `current_mean` is the mean brightness of the batch you checked. Use the exact `score` (p-value) and `threshold` (cutoff). Enter `DRIFT` when `drift_detected` is true and `NO DRIFT` when it is false.

| Batch | Reference mean (`reference_mean`) | Batch mean (`current_mean`) | Method | Score | Threshold | Result (`DRIFT` or `NO DRIFT`) |
| --- | --- | --- | --- | --- | --- | --- |
| `CURRENT` | | | | | | |
| `SHIFTED` | | | | | | |

- Final full test count:

### Question 5 · Explanation

Answer:
