# Algoritmos

Programming logic exercises written in [Calango](https://sae.unb.br/cae/conteudo/unbfga/cb/new_ambientedealgoritmo.html) (structured Portuguese). The repository contains six `.clg` files — the native extension of the Calango environment.

These algorithms are interactive console programs: they read input, validate it, and print the result.

## How to run

Calango is a Java environment (editor + interpreter). A JRE must be installed.

1. Download `Calango.jar` (historical version 1.1, used in UnB/FGA courses, or a community distribution such as [GeovanaRamos/calango](https://github.com/GeovanaRamos/calango)).
2. Start the environment, for example:

   ```bash
   java -jar Calango.jar
   ```

3. In the **File** menu, open the `.clg` file you want to run.
4. Run it with **F9** or **Algorithm > Run**.
5. Enter the values requested in the execution window (console).

The `.clg` files are plain text and can also be opened in any editor, but the Calango interpreter is required to execute them.

## Structure

| File | Algorithm | What it does |
| --- | --- | --- |
| `01.clg` | `horasMinutosSegundos` | Reads a number of hours and computes minutes (`hours * 60`) and seconds (`hours * 3600`). The file itself records the example: 24 hours → 1440 minutes and 86400 seconds. |
| `02.clg` | `pesquisaEntrePilotos` | Favorite Formula 1 team survey (minimum of 5 respondents). Votes: `F` Ferrari, `R` Red Bull, `W` Williams; any other key counts as another team. At the end it shows the total number of respondents and the votes for the three teams. It prints "Outra equipe privilegiada!" only when votes for other teams are **greater** than the sum of Ferrari, Williams, and Red Bull votes. |
| `03.clg` | `semNome` | Brazilian area-code (DDD) lookup: 61 Brasília, 71 Salvador, 11 São Paulo, 21 Rio de Janeiro, 32 Juiz de Fora, 19 Campinas, 27 Vitória, 31 Belo Horizonte. Any other DDD falls through to "Uma cidade no Brasil sem identificação...". |
| `04.clg` | `semNome` | Popularity survey in the Federal District among Brasiliense (`B`), Gama (`G`), and Ceilândia (`C`). Requires a non-empty interviewer name and at least 10 respondents; invalid votes are requested again. At the end it declares a winner or a tie. |
| `05.clg` | `semNome` | Construction-works survey: name, status code (1 to 6), and start month/year. Statuses: 1 completed, 2 design problems, 3 delayed transfers, 4 strike, 5 lack of materials, 6 lack of equipment. The month (1–12) is written in full. |
| `06.clg` | `semNome` | Cinema audience profile, organized with functions and procedures. For each session it reads the movie title, number of people, sex, and age; classifies the age group (child 3–13, teenager 14–17, adult 18–64, older adult 65–100); and finally compares the number of legal-age female and male attendees. |

## Notes observed in the source

Nothing below was changed in the `.clg` files; these are behaviors already visible in the source:

- In `05.clg`, the validation `enquanto(anoDaObra<2010 e anoDaObra>2019)` never enters the loop, because a year cannot be both less than 2010 **and** greater than 2019. The program message describes a range between 2010 and 2019, which would suggest `ou` instead of `e`.
- Still in `05.clg`, the leap-year test uses division (`anoDaObra/4==0 ou anoDaObra/400`) instead of the remainder (`mod` / `%`), so the result does not match the usual leap-year rule.
- In `02.clg`, the vote count for "another team" is accumulated but is not printed in the final summary — it is only used in the "privileged team" condition described above.

## License

This repository does not declare a license.
