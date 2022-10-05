
# Manage FHIR resources locally

## Create FHIR resources

When creating FHIR Resources, the SDK expects you to provide an Id. With the **FHIREngine beta release**, when creating a new Resource, if an Id is not provided, the SDK will return a generated UUID for that Resource 

### To create a patient

In this example, a new Patient for a Male with name of "Lance Thomas East" is created with unique identifier of '19682646'

```
val patient = Patient().apply{
  id = "19682646"
  gender = Enumerations.AdministrativeGender.MALE
  name = HumanName().apply {
    addGiven("Lance")
    addGiven("Thomas")
    family = "East"
  }
}

fhirEngine.create(patient)
```

Note: If using the alpha06 version use:

```
fhirEngine.save(patient)
```

## Read a FHIR Resource

To read the Patient resource with Id of "19682646"

```
try{
 val patient = fhirEngine.get<Patient>("19682646")
} catch (e : ResourceNotFoundException) {
 e.printStackTrace()
}
```

## Update FHIR resources
To update a resource on the device and store it in the engine

```
val updatedPatient = patient.copy().setActive(false)

fhirEngine.update(updatedPatient)

```

## Delete FHIR resources

```
fhirEngine.delete<Patient>("19682646")

Or 

fhirEngine.delete<Patient>(patient.logicalId)

```
