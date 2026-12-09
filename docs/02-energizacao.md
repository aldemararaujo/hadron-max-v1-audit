# LOG-002: Fase 2 — Energização e Testes de Subsistemas

- **Status:** Aguardando conclusão da Fase 1

## Roteiro Presencial de Testes e Critérios de Aceitação

1. **Passo 2.1 — Energização inicial e verificação da IHM:**
   - Confirmar chave da fonte ANDELI S-500-48 em 230V antes de ligar na tomada 220V.
   - Destravar o botão cogumelo vermelho girando no sentido horário.
   - Validar acendimento imediato do visor LCD gráfico verde, ausência de odores ou estalos elétricos e leitura das temperaturas ambientes do bico e da mesa (entre 20 °C e 35 °C, sem erros `MINTEMP` ou `MAXTEMP`).

2. **Passo 2.2 — Teste de ventilação e navegação no painel:**
   - Confirmar acionamento contínuo da ventoinha do dissipador do cabeçote extrusor logo após ligar.
   - Testar rolagem e clique do seletor giratório nos menus do LCD.

3. **Passo 2.3 — Teste de retorno à origem (Auto Home) com segurança:**
   - Manter a mão posicionada sobre o botão de emergência vermelho.
   - Acionar `Prepare - Auto Home` no LCD e verificar o deslocamento suave e a parada imediata de cada eixo (X, Y e Z) ao tocar a respectiva chave de fim de curso.

4. **Passo 2.4 — Ensaio térmico controlado do bico e da mesa:**
   - Acionar `Prepare - Preheat PLA` (200 °C no bico e 60 °C na mesa).
   - Monitorar subida contínua e estabilização sem quedas bruscas ou alarme `Thermal Runaway`.

5. **Passo 2.5 — Resfriamento seguro antes de desligar:**
   - Desativar aquecimento e aguardar a leitura do bico cair abaixo de 50 °C antes de cortar a energia geral (prevenção de entupimento por *heat creep*).
