## Enable Diagnostic settings for Entra ID

entra.microsoft.com > Monitoring & health > Diagnostic settings

```bicep
targetScope = 'tenant'

param settingName string = 'AzureSentinel_log-mon-prod-01'

@description('Full Azure resource ID of the existing Log Analytics workspace.')
param workspaceResourceId string

var enabledCategories = [
  'SignInLogs'
  'AuditLogs'
  'NonInteractiveUserSignInLogs'
  'ServicePrincipalSignInLogs'
  'ManagedIdentitySignInLogs'
  'ProvisioningLogs'
  'ADFSSignInLogs'
  'UserRiskEvents'
  'RiskyUsers'
  'NetworkAccessTrafficLogs'
  'RiskyServicePrincipals'
  'ServicePrincipalRiskEvents'
  'MicrosoftGraphActivityLogs'
  'EnrichedOffice365AuditLogs'
  'RemoteNetworkHealthLogs'
  'NetworkAccessAlerts'
  'NetworkAccessConnectionEvents'
  'MicrosoftServicePrincipalSignInLogs'
  'AzureADGraphActivityLogs'
  'NetworkAccessGenerativeAIInsights'
  'GraphNotificationsActivityLogs'
  'RiskyAgents'
  'AgentRiskEvents'
  'MicrosoftGraphPolicyLogs'
  'PreAuthenticationDiscoveryLogs'
]

resource entraDiagnostics 'Microsoft.Aadiam/diagnosticSettings@2017-04-01' = {
  name: settingName
  properties: {
    workspaceId: workspaceResourceId
    logs: [
      for category in enabledCategories: {
        category: category
        enabled: true
      }
    ]
  }
}
```

```powershell
az login --tenant '<tenant-id>'

$workspaceId = '/subscriptions/<subscription-id>/resourceGroups/rg-log-01/providers/Microsoft.OperationalInsights/workspaces/log-01'
$template = '.\entra-diagnostics.bicep'

az deployment tenant create --name entra-diagnostics --location westeurope `
  --template-file $template --parameters "workspaceResourceId=$workspaceId"
```
