# Gestão de Viagens (protótipo)

Protótipo navegável de um sistema corporativo de controle de viagens e despesas, em um único arquivo HTML que roda direto no navegador, sem servidor.

## Como abrir

Abra `index.html` no navegador. Os dados são de demonstração e as gravações são apenas simuladas (recarregar a página restaura os dados).

Usuários de demonstração (senha `Senha@123`):

- Administrador: `admin@empresa.local`
- Solicitante: `solicitante@empresa.local`
- Aprovador: `aprovador@empresa.local`

## Funcionalidades

- Painel inicial com indicadores
- Viagens, despesas (BRL, USD, EUR) e comprovantes
- Orçamentos com fluxo de aprovação e histórico
- Pedidos de refeição e hospedagem
- Notas fiscais, fornecedores, mapa (Leaflet + OpenStreetMap) e comparador de hotéis
- Agenda, grade semanal e calendário mensal
- Limites de gasto, auditoria, configurações de câmbio e usuários (administrador)

## Observações

O arquivo é gerado por `scripts/build-prototype.js` a partir do projeto principal. O mapa precisa de internet para carregar o Leaflet e os mapas.
