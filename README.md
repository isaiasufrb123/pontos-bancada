# Pontos de teste — Estação de bancada

Banco público de **pontos de teste** de placas de celular e notebook (TX da UART, PWRKEY, VIO, reset, PS_HOLD…),
principalmente de aparelhos sem esquema nem board view. Cada foto tem o ponto marcado com um círculo vermelho.

A página da estação (`http://bancada.local`, aba Ferramentas → Pontos de teste) consulta este banco direto
daqui. Para contribuir, use **+ Cadastrar ponto** na estação: ela gera um arquivo `.ponto`, que é enviado ao
responsável; depois de conferido, ele é publicado aqui.

## Estrutura
- `indice.json` — lista de pontos: `id, marca, modelo, placa, plataforma, tipo, tensao, baud, obs, autor, data, foto, marcas`
  (`marcas` = posições dos círculos, de 0 a 1 em relação à largura e à altura da foto).
- `fotos/<id>.jpg` — foto com o ponto já marcado.

Confira sempre com o multímetro antes de ligar qualquer fio: versões diferentes da mesma placa podem mudar o ponto.
