# Triggering a new risk assessment calculation

To trigger calculation of risk assessments, you should issue an HTTP POST request

`POST /calculate`

The POST request body must be formatted as application/x-www-form-urlencoded with the following keys specified:
* fhirEndpointUrl - The base URL of the FHIR server where the patient record is stored
* patientId - The identifier for the patient for which the risk assessment should be calculated. Patient demographic information will be retrieved by making an HTTP GET request to fhirEndpointUrl + "/Patient/" + patientId. Requests for other resources will use the patientId as part of the FHIR search query.
* timestamp - This is the time for which the risk assessment should be calculated. This parameter allows for the calculation of historical risk assessments. All FHIR data which has dates of the clinical events happening after the timestamp will be ignored in the assessment calculation. Timestamps must be provided in RFC3339 format.

When the POST request to calculate risk assessments is received, the server will then go through the list of risk assessments and preform the calculations, retrieving whatever FHIR resources are necessary in the process. For each assessment that is calculated, a new RiskAssessment FHIR resource will be created on the FHIR server specified by the fhirEndpointUrl parameter. The RiskAssessment resource will have the basis attribute set as a URL to a Pie resource hosted by the risk assessment service. The Pie resource describes the various components of the assessment and the contribution of those components to the assessment for the particular patient.

# Pies

Each RiskAssessment has a corresponding Pie. A Pie is a description of a particular risk calculation. A Pie can be retrieved by an HTTP GET request:

`GET /pies/1234`

In this example, "1234" represents the id for a Pie resource. The response will be in JSON format. The JSON has the following structure:

## Pie
* patient - The URL of the patient that this Pie refers to
* created - The date and time when the assessment was created
* slices - An array of Slices

## Slices
* name - A descriptive name of the slice of the pie
* weight - The weight this slice has with respect to the overall risk calculation algorithm. This is in integer value between 1 and 100. Weights for all slices in a Pie should sum up to 100.
* value - The actual contribution of this component into the risk assessment for this patient at the point in time for which the assessment was created.
* maxValue - The maximum value this Slice can have. In some cases, the slices are unbounded. For example, the number of medications that a patient is taking. In this case, the maxValue property is omitted in the Slice.