# Triggering a new risk assessment calculation

To trigger calculation of risk assessments, you should issue an HTTP POST request

`POST /calculate`

The POST request body must be formatted as application/x-www-form-urlencoded with the following keys specified:
* fhirEndpointUrl - The base URL of the FHIR server where the patient record is stored
* patientId - The identifier for the patient for which the risk assessment should be calculated. Patient demographic information will be retrieved by making an HTTP GET request to fhirEndpointUrl + "/Patient/" + patientId. Requests for other resources will use the patientId as part of the FHIR search query.
* timestamp - This is the time for which the risk assessment should be calculated. This parameter allows for the calculation of historical risk assessments. All FHIR data which has dates of the clinical events happening after the timestamp will be ignored in the assessment calculation. Timestamps must be provided in RFC3339 format.

When the POST request to calculate risk assessments is received, the server will then go through the list of risk assessments and preform the calculations, retrieving whatever FHIR resources are necessary in the process. For each assessment that is calculated, a new RiskAssessment FHIR resource will be created on the FHIR server specified by the fhirEndpointUrl parameter. The RiskAssessment resource will have the basis attribute set as a URL to a Pie resource hosted by the risk assessment service. The Pie resource describes the various components of the assessment and the contribution of those components to the assessment for the particular patient.