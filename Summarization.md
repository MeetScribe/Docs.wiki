# Summarization

## Endpoint
```
https://na-prod.meetscribeapi.com/v1/summary/external
```

## Request
```
{
  "credentialId": "Temporarily not needed",
  "credentialSecret": "Temporarily not needed",
  "text": "<Your text to be summarized>"
  "percentage": [1,99] 
}
```
* Percentage is the percentage to reduce the original text down too. Must be within [1,99]

## Response
```
{
  "sentences": []
}
```