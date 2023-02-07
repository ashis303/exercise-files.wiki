# Welcome to the exercise-files wiki!

## Git Hub Action Baseline
This repository demonstrates recommended ways to deploy and manage GitHub actions and Azure pipelines. To learn more about how enterprises can look at setting up their team and manage in terms of a separation of concerns and automation / CI/CD, please take a look at our [Automation baseline repo](https://github.com/ashis303/exercise-files).

### GitHub Action Architecture Diagram:
* Arch Components involved:
  > Git repos, Git Actions, Branches 
  >> Pull requests, approvers etc.

![architecture diagram](https://github.com/ashis303/exercise-files/blob/main/Media/iac-github-actions.png)

## Sample Code Block
```
az ad sp create-for-rbac --name "myApp" --role contributor --scopes /subscriptions/{subscription-id}/resourceGroups/{resource-group} --sdk-auth

Replace {subscription-id}, {resource-group} with the subscription, and resource group details. The command should output a JSON object similar to the example below:

  {
    "clientId": "<GUID>",
    "clientSecret": "<GUID>",
    "subscriptionId": "<GUID>",
    "tenantId": "<GUID>",
    (...)
  }

```

## Contributing

This project welcomes contributions and suggestions.  Most contributions require you to agree to a Contributor License Agreement (CLA) declaring that you have the right to and actually do, grant us the rights to use your contribution. For details, visit https://cla.opensource.microsoft.com.



***



