# Procedimento Operacional Padrão (POP) — Wietech Hadron Max V1

Instrução obrigatória para alunos, pesquisadores e operadores técnicos antes, durante e após o uso da impressora 3D.

## 1. Checklist Rápido Pré-Operação

- **Limpeza do vidro:** Limpar a superfície da mesa fria com papel toalha e álcool isopropílico para remover oleosidade.
- **Nivelamento:** Conferir estabilidade da mesa e tensão das molas inferiores.
- **Carretel de filamento:** Posicionar o rolo exclusivamente no suporte externo dedicado (nunca apoiar objetos sobre a mesa de vidro ou guias).
- **Segurança:** Verificar se o botão de emergência vermelho está destravado e desobstruído.

## 2. Parâmetros Recomendados por Polímero

| Polímero | Bico (°C) | Mesa (°C) | Velocidade (mm-s) | Ventoinha (%) | Preparo de Aderência no Vidro |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **PLA** | 195 a 210 °C | 60 °C | 45 a 55 mm-s | 100% | Vidro limpo e desengordurado com álcool isopropílico |
| **PETG** | 230 a 245 °C | 75 a 85 °C | 35 a 45 mm-s | 30% a 50% | Camada de cola bastão ou fita azul para evitar arrancar lascas do vidro |

## 3. Encerramento e Manutenção Preventiva

- **Resfriamento obrigatório:** Nunca desligar a chave geral com o bico acima de 50 °C.
- **Remoção de peças:** Aguardar o resfriamento completo da mesa antes de retirar a peça impressa.
- **Manutenção a cada 50 horas:** Conferir tensão das correias GT2 dos eixos X e Y, limpar fusos roscados do eixo Z com pano seco e aplicar graxa sintética leve.

## 4. Diagnóstico Rápido de Falhas

| Anomalia | Causa Provável | Ação Corretiva Imediata |
| :--- | :--- | :--- |
| Bico entupido com clique no extrusor | Resíduo carbonizado ou temperatura baixa | Elevar temperatura em 15 °C e usar agulha de 0,4 mm |
| Descolamento na primeira camada | Bico distante ou gordura no vidro | Refazer nivelamento em 4 pontos com folha A4 e limpar com álcool isopropílico |
| Deslocamento de camadas (Layer Shift) | Correia GT2 frouxa ou perda de passos nos drivers DM | Reapertar tensionadores das correias e verificar ventilação dos drivers externos |
| Erro térmico (Thermal Runaway) | Termistor solto no bloco ou vento direto no bico | Desligar máquina, revisar fixação do termistor e meia de silicone do bloco |
