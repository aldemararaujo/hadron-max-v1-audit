# LOG-003: Fase 3 — Calibração Geométrica e Primeira Impressão

- **Status:** Aguardando conclusão da Fase 2

## Etapas de Ajuste Fino e Comissionamento

1. **Passo 3.1 — Nivelamento manual da mesa de vidro em 4 pontos:**
   - Aquecer a mesa a 60 °C, executar `Auto Home` e liberar motores em `Prepare - Disable Steppers`.
   - Posicionar o bico sobre os 4 cantos (próximo às molas de ajuste) usando uma folha de papel sulfite A4 de 75 g até sentir leve atrito ao deslizar. Repetir duas voltas completas para compensar o efeito gangorra.

2. **Passo 3.2 — Carregamento e purga de filamento PLA 1,75 mm:**
   - Pré-aquecer o bico a 200 °C, cortar a ponta do filamento em chanfro de 45 graus, acionar a alavanca do extrusor direto Wietech e conduzir o filamento até extrudar um fio contínuo e uniforme pelo bico de 0,4 mm.

3. **Passo 3.3 — Configuração do perfil base no fatiador (PrusaSlicer ou UltiMaker Cura):**
   - **Volume de impressão:** X 300 mm, Y 300 mm, Z 300 mm (origem no canto frontal esquerdo)
   - **Filamento e bico:** 1,75 mm e 0,4 mm
   - **Altura de camada padrão:** 0,20 mm
   - **Temperaturas (PLA):** Bico 200 °C, Mesa 60 °C
   - **Velocidade de impressão:** 45 a 50 mm-s
   - **Retração (Direct Drive):** Distância de 1,5 mm a 35 mm-s

4. **Passo 3.4 — Impressão de peça de validação:**
   - Fatiar o Cubo de Calibração XYZ (20 mm × 20 mm × 20 mm) e imprimir via cartão SD.
   - Acompanhar toda a primeira camada para validar aderência e esmagamento uniforme no vidro.
   - Medir a peça fria com paquímetro digital (tolerância esperada de mais ou menos 0,2 mm).
