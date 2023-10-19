`az acr login --name <your-registry-name>`

`docker pull <your-registry-name>.azurecr.io/<your-image-name>:<image-tag>` (docker pull prodprogpmdacr.azurecr.io/gpmd/gpmdinputapi:prod_202310184
)

`docker run --env-file .env -p 8081:8080 prodprogpmdacr.azurecr.io/gpmd/gpmdinputapi:prod_202310184`
