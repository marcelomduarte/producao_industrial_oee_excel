# 📚 Dicionário de Dados

## Arquivo: `data_base_oee.xlsx`

| Campo | Tipo de Dado | Exemplo | Descrição |
|-------|-------------|---------|-----------|
| **Data** | Data (DD/MM/AAAA) | 02/01/2020, 03/01/2020 | Data da operação/registro diário |
| **Linha** | Texto (String) | Linha 1, Linha 2, Linha 3 | Identificação da linha de produção |
| **Máquina** | Texto (String) | Máquina 1, Máquina 2 | Identificação individual do equipamento |
| **Horas Programadas** | Numérico (Decimal) | 8,8; 10,5; 12,0 | Tempo total planejado para operação (horas) |
| **Horas Produtivas** | Numérico (Decimal) | 6,6; 7,3; 9,2 | Tempo efetivo de produção (horas) |
| **Horas Paradas** | Numérico (Decimal) | 2,2; 1,5; 2,8 | Tempo de inatividade/manutenção (horas) |
| **Peças Programadas** | Numérico (Inteiro) | 180, 220, 990 | Quantidade planejada de produção (unidades) |
| **Peças Boas** | Numérico (Inteiro) | 104, 95, 525 | Produção conforme especificações (unidades) |
| **Peças Ruins** | Numérico (Inteiro) | 76, 125, 465 | Produção rejeitada/defeituosa (unidades) |
