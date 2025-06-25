# Introdução ao FHIR (Fast Healthcare Interoperability Resources)

O FHIR é um padrão internacional para troca de informações em saúde. Ele permite que sistemas diferentes compartilhem dados estruturados de forma interoperável.

## Como o DermaSync se aproxima do FHIR?

- `Patient`: gênero, idade (não usamos nomes por ética)
- `Condition`: sintomas, regiões afetadas
- `MedicationStatement`: medicamentos e posologia
- `Procedure`: terapias realizadas
- `Observation`: relato subjetivo do paciente

## Exemplo de mapeamento DermaSync → FHIR

```json
{
  "resourceType": "Patient",
  "gender": "female",
  "birthDate": "1996-01-01"
}
