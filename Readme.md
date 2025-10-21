# Conversor de Medidas Imperiais

Um conversor completo de medidas imperiais para métricas desenvolvido com JavaScript, HTML e CSS. Permite conversões entre sistemas imperial e métrico para comprimento, peso, temperatura e volume.

## Funcionalidades

- **Conversão em Múltiplas Categorias**:
  - Comprimento (polegadas, pés, jardas, milhas, mm, cm, m, km)
  - Peso (onças, libras, gramas, quilogramas)
  - Temperatura (Celsius, Fahrenheit, Kelvin)
  - Volume (onças fluidas, pints, quarts, galões, ml, l)

- **Interface Intuitiva**:
  - Navegação por abas entre categorias
  - Design responsivo para todos os dispositivos
  - Histórico de conversões
  - Conversões rápidas com um clique

- **Recursos Avançados**:
  - Fórmulas de conversão exibidas
  - Inversão rápida de unidades
  - Comparação visual entre valores
  - Limpeza fácil dos campos

## Como Usar

1. Selecione a categoria desejada (Comprimento, Peso, Temperatura ou Volume)
2. Insira o valor a ser convertido
3. Selecione a unidade de origem no campo "De"
4. Selecione a unidade de destino no campo "Para"
5. Clique em "Converter" para ver o resultado

### Botões Especiais

- **Inverter**: Troca as unidades de origem e destino
- **Limpar**: Limpa todos os campos e resultados
- **Conversões Rápidas**: Clique em qualquer conversão pré-definida para preencher automaticamente

## Tecnologias Utilizadas

- **HTML5**: Estrutura semântica e acessível
- **CSS3**: Estilização moderna com Grid, Flexbox e variáveis CSS
- **JavaScript Vanilla**: Lógica de conversão sem dependências externas

## Fórmulas de Conversão

### Comprimento
- 1 polegada = 2.54 centímetros
- 1 pé = 30.48 centímetros
- 1 jarda = 0.9144 metros
- 1 milha = 1.60934 quilômetros

### Peso
- 1 onça = 28.3495 gramas
- 1 libra = 0.453592 quilogramas

### Volume
- 1 onça fluida = 29.5735 mililitros
- 1 galão = 3.78541 litros

### Temperatura
- °F para °C: (°F - 32) × 5/9
- °C para °F: (°C × 9/5) + 32
- °C para K: °C + 273.15

## Executando o Projeto

Para executar este conversor:

1. Faça o download ou clone o repositório
2. Abra o arquivo `index.html` em qualquer navegador moderno
3. Não é necessário servidor web ou instalação de dependências

## Estrutura do Código

- `conversionFactors`: Objeto contendo todos os fatores de conversão
- `converterUnidade()`: Função para conversão de unidades regulares
- `converterTemperatura()`: Função especial para conversão de temperatura
- `updateQuickConversions()`: Atualiza as conversões rápidas baseadas na categoria
- `addToHistory()`: Gerencia o histórico de conversões

## Personalização

O código é modular e fácil de personalizar:

- Adicione novas unidades modificando o objeto `conversionFactors`
- Altere o tema modificando as variáveis CSS no início do arquivo
- Adicione novas categorias seguindo o padrão existente
