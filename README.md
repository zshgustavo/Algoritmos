# Algoritmos

Exercícios de lógica de programação em [Calango](https://sae.unb.br/cae/conteudo/unbfga/cb/new_ambientedealgoritmo.html) (português estruturado). O repositório reúne seis arquivos `.clg` — a extensão nativa do ambiente Calango — sem README até agora.

Os algoritmos são programas interativos de console: pedem dados, validam a entrada e exibem o resultado.

## Como executar

O Calango é um ambiente Java (editor + interpretador). É preciso ter o JRE instalado.

1. Baixe o `Calango.jar` (versão histórica 1.1, usada em cursos da UnB/FGA, ou uma distribuição mantida pela comunidade, como a de [GeovanaRamos/calango](https://github.com/GeovanaRamos/calango)).
2. Execute o ambiente, por exemplo:

   ```bash
   java -jar Calango.jar
   ```

3. No menu **Arquivo**, abra o `.clg` desejado.
4. Execute com **F9** ou pelo menu **Algoritmo > Executar**.
5. Informe os valores pedidos na janela de execução (console).

Os arquivos `.clg` são texto puro e também podem ser lidos em qualquer editor, mas o interpretador do Calango é necessário para rodá-los.

## Estrutura

| Arquivo | Algoritmo | O que faz |
| --- | --- | --- |
| `01.clg` | `horasMinutosSegundos` | Lê uma quantidade de horas e calcula os minutos (`horas * 60`) e os segundos (`horas * 3600`). O próprio arquivo registra o exemplo: 24 horas → 1440 minutos e 86400 segundos. |
| `02.clg` | `pesquisaEntrePilotos` | Pesquisa de equipe favorita da Fórmula 1 (mínimo de 5 entrevistados). Votos: `F` Ferrari, `R` Red Bull, `W` Williams; qualquer outra tecla conta como outra equipe. Ao final, mostra o total de entrevistados e os votos das três equipes. Exibe "Outra equipe privilegiada!" somente se os votos de outras equipes forem **maiores** que a soma dos votos de Ferrari, Williams e Red Bull. |
| `03.clg` | `semNome` | Consulta de DDD: 61 Brasília, 71 Salvador, 11 São Paulo, 21 Rio de Janeiro, 32 Juiz de Fora, 19 Campinas, 27 Vitória, 31 Belo Horizonte. Qualquer outro DDD cai em "Uma cidade no Brasil sem identificação...". |
| `04.clg` | `semNome` | Pesquisa de popularidade no DF entre Brasiliense (`B`), Gama (`G`) e Ceilândia (`C`). Exige nome do entrevistador (não vazio) e no mínimo 10 entrevistados; votos inválidos são pedidos de novo. Ao final, declara o vencedor ou empate. |
| `05.clg` | `semNome` | Levantamento de obras: nome, código de situação (1 a 6) e mês/ano de início. Situações: 1 concluída, 2 problemas no projeto, 3 atraso nos repasses, 4 greve, 5 falta de materiais, 6 falta de equipamentos. O mês (1–12) é escrito por extenso. |
| `06.clg` | `semNome` | Levantamento do perfil do público de um cinema, organizado em funções e procedimentos. Para cada sessão lê título do filme, quantidade de pessoas, sexo e idade; classifica a faixa etária (criança 3–13, adolescente 14–17, adulto 18–64, idoso 65–100) e, no fim, compara a quantidade de maiores de idade do sexo feminino e masculino. |

## Observações lidas no código

Nada abaixo foi alterado nos arquivos `.clg`; são apenas comportamentos visíveis no fonte:

- Em `05.clg`, a validação `enquanto(anoDaObra<2010 e anoDaObra>2019)` nunca entra no laço, porque um ano não pode ser menor que 2010 **e** maior que 2019 ao mesmo tempo. A mensagem do programa fala em intervalo entre 2010 e 2019, o que sugeriria `ou` no lugar de `e`.
- Ainda em `05.clg`, o teste de ano bissexto usa divisão (`anoDaObra/4==0 ou anoDaObra/400`) em vez do resto da divisão (`mod` / `%`), então o resultado não corresponde à regra usual de ano bissexto.
- Em `02.clg`, a quantidade de votos de "outra equipe" é acumulada, mas não é impressa no resumo final — só entra na condição de "equipe privilegiada" descrita acima.

## Licença

O repositório não declara uma licença.
