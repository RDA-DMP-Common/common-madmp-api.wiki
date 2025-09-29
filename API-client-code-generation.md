The following scripts can be used to help you quickly generate API client code that you can integrate into your application.

We recommend using [Open API Tools - openapi-generator-cli](https://github.com/OpenAPITools/openapi-generator-cli).

This tool will use this repository's OpenAPI specification to generate an SDK that includes models that represent the various components of a maDMP (e.g. dataset, project, etc.), tests, and middleware to help you handle serialization, headers, etc.

Code generation can help you:
- Eliminate the need to write manual boilerplate code
- Reduce errors and mismatches between your application and DMP Tool systems
- Improve developer productivity and API integration speed

**Go**:
```
docker run --rm -v ${PWD}/:/local openapitools/openapi-generator-cli generate \
    -i https://raw.githubusercontent.com/RDA-DMP-Common/common-madmp-api/refs/heads/init/openapi.yaml \
    -g go \
    -o /local/go-sdk \
    --additional-properties=enumClassPrefix=true,generateInterfaces=true,generateAliasAsModel=true
```

**Python**:
```
docker run --rm -v ${PWD}/:/local openapitools/openapi-generator-cli generate \ 
    -i https://raw.githubusercontent.com/RDA-DMP-Common/common-madmp-api/refs/heads/init/openapi.yaml \
    -g python \
    -o /local/python-sdk
```

**Typescript**:
```
docker run --rm -v ${PWD}/:/local openapitools/openapi-generator-cli generate \
    -i https://raw.githubusercontent.com/RDA-DMP-Common/common-madmp-api/refs/heads/init/openapi.yaml \
    -g typescript \
    -o /local/typescript-sdk \
    --additional-properties=enumClassPrefix=true,generateInterfaces=true,supportDiscriminator=false
```

**PHP**:
```
docker run --rm -v ${PWD}/:/local openapitools/openapi-generator-cli generate
     -i https://raw.githubusercontent.com/RDA-DMP-Common/common-madmp-api/refs/heads/init/openapi.yaml     
     -g php
     -o /local/php-sdk
     --additional-properties=packageName=MadmpClient,invokerPackage=MadmpClient,composerVendorName=rda,composerProjectName=madmp-client
```