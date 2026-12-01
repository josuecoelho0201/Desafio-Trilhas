Grupo: Josué Coelho, Khauã Henrique e Erik Prado
Josué - Criou o ambiente e códigos
Khauã - Escolheu o banco de dados, gerou os valores utilizados e auxiliou parte dos códigos
Erik - Realizou as analises textuais e Readme 

## 1. Carregamento e limpeza dos dados

### Quantas linhas e colunas existem?

A base de dados utilizada possui 731 linhas e 16 colunas, contendo informações diárias sobre o compartilhamento de bicicletas durante os anos de 2011 e 2012.

Cada linha representa um dia de operação do serviço, enquanto as colunas apresentam informações sobre datas, condições climáticas, características dos dias e quantidade de bicicletas alugadas.

### Quais são os tipos de cada coluna?

A base apresenta três tipos principais de dados:

- **Inteiros (int64):** instant, season, yr, mnth, holiday, weekday, workingday, weathersit, casual, registered e cnt.
- **Decimais (float64):** temp, atemp, hum e windspeed.
- **Texto (object):** dteday, que representa a data inicialmente carregada como texto.

Posteriormente, a coluna dteday foi convertida para o formato datetime, permitindo trabalhar corretamente com informações de data.

### Há valores ausentes ou duplicados?

Após a verificação utilizando Pandas, identificamos que:

- **Valores ausentes:** nenhum.
- **Registros duplicados:** nenhum.

Dessa forma, não foi necessário excluir registros ou preencher valores ausentes.

### Tratamento realizado

Foi realizada a conversão da coluna de data para o formato datetime e foram criadas duas novas colunas para facilitar as análises:

- `dia_semana`: apresenta o nome correspondente ao dia da semana.
- `tipo_dia`: classifica os registros entre dias úteis e dias não úteis.

Essas modificações facilitaram os agrupamentos e as comparações realizadas durante a análise exploratória.

## 4. Teste de hipótese

### Quais são as hipóteses nula e alternativa?

Para verificar se existe diferença na quantidade de bicicletas alugadas entre dias úteis e dias não úteis, utilizamos o teste t de Welch.

Foram estabelecidas as seguintes hipóteses:

- **H₀ (hipótese nula):** não existe diferença estatisticamente significativa entre a média de aluguéis em dias úteis e dias não úteis.
- **H₁ (hipótese alternativa):** existe diferença estatisticamente significativa entre a média de aluguéis em dias úteis e dias não úteis.

Foi adotado um nível de significância de 5% (α = 0,05).

### Qual foi o valor-p?

O teste t de Welch apresentou os seguintes resultados:

- Média de aluguéis em dias úteis: 4.584,82.
- Média de aluguéis em dias não úteis: 4.330,17.
- Estatística t: 1,6014.
- Valor-p: 0,1101.

### A diferença é real ou pode ter sido por acaso?

Como o valor-p (0,1101) é superior ao nível de significância de 0,05, não rejeitamos a hipótese nula.

Isso significa que não encontramos evidências estatísticas suficientes para afirmar que existe uma diferença significativa entre as médias dos dois grupos.

Embora os dias úteis apresentem uma média de aluguéis superior à dos dias não úteis, essa diferença observada pode ser explicada pela variabilidade dos dados.

Portanto, não podemos afirmar que a diferença encontrada representa uma diferença estatisticamente significativa. Isso também não significa que as médias sejam necessariamente iguais.

## 5. Comunicação dos resultados

### O que descobrimos?

A análise exploratória dos dados permitiu identificar alguns padrões importantes no compartilhamento de bicicletas.

Na análise por dia da semana, observamos que sexta-feira apresentou a maior média de aluguéis, com aproximadamente 4.690 bicicletas por dia. Já domingo apresentou a menor média, com aproximadamente 4.229 bicicletas.

Na análise da temperatura, encontramos uma correlação positiva de 0,6275 com a quantidade de bicicletas alugadas. Esse resultado indica que temperaturas mais elevadas tendem a estar associadas a uma maior quantidade de aluguéis.

Também identificamos que a média de aluguéis em dias úteis foi de 4.584,82, enquanto nos dias não úteis foi de 4.330,17. Entretanto, o teste de hipótese não identificou uma diferença estatisticamente significativa entre esses grupos.

### Algum resultado foi inesperado?

Um resultado interessante foi a diferença entre as médias de aluguéis em dias úteis e não úteis.

Inicialmente, os dias úteis apresentaram uma quantidade média maior de aluguéis. Entretanto, após a realização do teste t de Welch, verificamos que essa diferença não foi estatisticamente significativa.

Outro resultado relevante foi a correlação positiva entre temperatura e quantidade de aluguéis, indicando uma associação considerável entre essas variáveis.

### Quais limitações a análise tem?

A análise apresenta algumas limitações que precisam ser consideradas:

- Os dados abrangem somente os anos de 2011 e 2012, não representando necessariamente o comportamento atual dos usuários.
- A análise utiliza dados diários, não permitindo identificar detalhes específicos sobre horários de maior movimento.
- A correlação entre temperatura e aluguéis não comprova uma relação de causa e efeito.
- Outros fatores, como chuva, umidade, feriados e sazonalidade, também podem influenciar a quantidade de bicicletas alugadas.
- O teste de hipótese compara os grupos considerando observações independentes, mas os registros são de dias consecutivos e podem apresentar dependência temporal.

Portanto, os resultados permitem compreender alguns padrões de utilização do serviço, mas devem ser interpretados considerando essas limitações.
