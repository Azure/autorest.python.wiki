# Test Analytics

autorest-beta --use=D:\VSProjects\autorest.python.v3 --add-credentials --payload-flattening-threshold=2 --namespace=azure.cognitiveservices.language.textanalytics --package-name=azure-cognitiveservices-language-textanalytics --no-namespace-folders ---clear-output-folder --output-folder=TextAnalytics/Code --input-file=https://raw.githubusercontent.com/Azure/azure-rest-api-specs/master/specification/cognitiveservices/data-plane/TextAnalytics/preview/v3.0-preview.1/TextAnalytics.json --credential-scopes=https://cognitiveservices.azure.com/.default

https://raw.githubusercontent.com/Azure/azure-rest-api-specs/master/specification/cognitiveservices/data-plane/TextAnalytics/preview/v3.0-preview.1/TextAnalytics.json

# Storage

autorest-beta ..\azure-sdk-for-python\sdk\storage\azure-storage-blob\swagger\README.md --use=.