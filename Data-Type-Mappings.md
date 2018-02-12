# HDS to QDM

|**QDM**| **HDS** | **Patient API** |
| --- | --- | --- |
| `AdverseEvent` |||
|| `Address` | `(core.js.coffee) Address` |
| `AllergyIntolerance` | `Allergy` | `Allergy` |
| `AssessmentPerformed`, `AssessmentRecommended` | `Assessment` | `Assessment` |
| `PatientCareExperience`, `ProviderCareExperience` | `CareExperience` | `CareExperience` |
| `CareGoal` | `CareGoal` | `CareGoal` |
| `Id` | `CDAIdentifier` | `(provider.js.coffee) providerID` |
| `ResultComponent` | `CodedResultValue` | `Result` |
| `Component` | something | something|
| `CommunicationFromPatientToProvider`, `CommunicationFromProviderToPatient`, `CommunicationFromProviderToProvider` | `Communication` | `Communication` |
| `Diagnosis`, `PatientCharacteristicClinicalTrialParticipant`, `PatientCharacteristicExpired` | `Condition` | `Condition` |
|| `EncounterPrincipalDiagnosis` | `Encounter` |
| `EncounterOrder`, `EncounterPerformed`, `EncounterRecommended` | `Encounter` | `Encounter` |
| `Symptom` | `Entry` | something |
| `FacilityLocation` | `Facility` | `(core.js.coffee) Facility` |
| `FamilyHistory` | `FamilyHistory` | `FamilyHistory` |
|| `FulfillmentHistory` | `(medication.js.coffee) Fulfillment` |
|| `FunctionalStatus` | `FunctionalStatus` |
|| `Guarantor` | `Provider` |
| `ImmunizationAdministered`, `ImmunizationOrder` | `Immunization` | `Immunization` |
| `PatientCharacteristicPayer`, `Participation` | `InsuranceProvider` | `(core.js.coffee) CodedValue` |
| `LaboratoryTestOrder`, `LaboratoryTestPerformed`, `LaboratoryTestRecommended` | `LabResult` | `Result` |
| `DeviceApplied`, `DeviceOrder`, `DeviceRecommended` | `MedicalEquipment` | `MedicalEquipment` |
| `MedicationActive`, `MedicationAdministered`, `MedicationDischarge`, `MedicationDispensed`, `MedicationOrder`, `SubstanceAdministered`, `SubstanceOrder`, `SubstanceRecommended` | `Medication` | `Medication` |
|| `OrderInformation` | `(medication.js.coffee) OrderInformation` |
|| `Organization` | `(core.js.coffee) Organization` |
|| `PatientPreference` | `(core.js.coffee) CodedEntryList` |
|| `Person` | `(core.js.coffee) Person` |
|| `Personable` | something |
|| `PhysicalQuantityResultValue` | `(core.js.coffee) PhysicalQuantity` |
| `ProcedureOrder`, `ProcedurePerformed`, `ProcedureRecommended`, `DiagnosticStudyPerformed`, `DiagnosticStudyRecommended` `InterventionRecommended`, `InterventionOrder`, `InterventionPerformed`, `PhysicalExamPerformed`, `PhysicalExamOrder`, `PhysicalExamRecommended`, `DiagnosticStudyOrder` | `Procedure` | `Procedure` |
|| `ProviderPerformance` | something |
|| `ProviderPreference` | `(core.js.coffee) CodedEntryList` |
| `ProviderCharacteristic` | `Provider` | `Provider` |
| `Patient`, `PatientCharacteristic`, `PatientCharacteristicBirthdate`, `PatientCharacteristicEthnicity`, `PatientCharacteristicRace`, `PatientCharacteristicSex` | `Record` | something |
|| `Reference` | `Exists in HQMF2js patient_api_extension.js.coffee` |
|| `ResultValue` | `Result` |
|| `Support` | (patient.js.coffee) Supports` |
|| `Telecom` | (core.js.coffee) Telecom` |
|| `ThingWithCodes` | something |
|| `Transfer` | `(core.js.coffee) CodedValue` |
|| `TreatingProvider` | `Provider` |
|| `VitalSign` | `(core.js.coffee) CodedEntryList` |

# Patient API to QDM