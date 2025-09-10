Welcome to the stack wiki!

### Commands to trigger reproducible scripts

- `python src/stack/pipeline.py pipeline.type=true`
- `python src/stack/pipeline.py pipeline.local=true pipeline.type="data"` ("data", "train", "full")
- `python src/stack/pipeline.py model.passed_model="svc"` ("svc", "random_forest", "knn")
- `python src/stack/pipeline.py hydra.mode = MULTIRUN model.passed_model="svc","Random_forest"` ("svc", "random_forest", "knn")
 