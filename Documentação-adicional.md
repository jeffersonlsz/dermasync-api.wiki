# Esquema Padrão dos Relatos DermaSync (.jsonl)

Todos os relatos processados devem seguir este schema base para garantir consistência, anonimização e capacidade computacional downstream.

```json
{
  "id": "relato_000001",
  "genero": "feminino",
  "idade": 28,
  "sintomas": ["coceira intensa", "pele ressecada"],
  "regioes_afetadas": ["braços", "pescoço"],
  "medicamentos": [
    {
      "nome": "Fenergan",
      "frequencia": "1x ao dia",
      "duracao": "10 dias"
    }
  ],
  "produtos_naturais": ["óleo de girassol"],
  "terapias_realizadas": ["banho de aveia"],
  "relato_original": "Texto integral...",
  "anonimizado": true,
  "fonte": "facebook",
  "data_extracao": "2025-06-25"
}