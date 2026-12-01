# FalaAI.Api.Model.ParticipantDiagnostic

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Interlocutor** | **string** | Exact speaker label from the dialog (e.g. &#39;Speaker 1&#39;) | 
**Role** | **string** | Role (always EN-US token): agent | client | bot | agent_requester | agent_custodian (null when not informed/inferred) | [optional] 
**Name** | **string** | Participant name if mentioned in the dialogue | [optional] 
**Confidence** | **string** | high | medium | low | [optional] 
**Source** | **string** | Role source (input/inferred) | [optional] 
**Evidence** | **string** | Primeira evidencia valida (compatibilidade; no timestamps) | [optional] 
**Evidences** | **List&lt;string&gt;** | Ate 3 evidencias literais discriminantes do papel | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

