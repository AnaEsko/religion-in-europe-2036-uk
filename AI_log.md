# AI-Use Log — Religion in Europe, 2036 (Great Britain)

## 1. Tool, tier, and date
- Tool: Gemini
- Tier: Free tier
- Date: December 3, 2026

## 2. Exact prompts (verbatim)
- "що треба зробити?"
- "Це воно?"
- "Скільки по часу займе ця робота?"
- "Велико Британію, давай пайтон, і можеш сам зробити більшу частину, а що обов’язково повинна я зробити?"
- "окей ще раз, куди мені цей код вставляти?"
- "у мене ще є цей файл, він чимось корисний, що прискорить роботу?"
- "окей, що мені тепер робити?"
- "1. зробила
1. зробила
2. наче все є
3. я не розумію що робити"
- "я змогла прикріпити поки що 1 файл з двох, мені дочекатись поки погрузить, щоб прикріпити інший?"
- "окей, тобто коли я завантажу усі файли та запущу усі комірки, тоді можна переходити до наступних етапів? скільки по часу реалістично з твоєю допомогою це займе?"
- "щодо git hub, я там робила вже щось зі своїми одногрупниками, щоб не гаяти час мені зайти на нього та що варто подивитись? поки грузять файли"
- "поли лише один файл грузить, за 12 хв на 62%"
- "все нормально?"
- "далі пиши українською. я вже створила репозиторій, тепер чекаю коли догрузиться перший файл, щоб прікрипити другий. Що я зараз можу робити?"
- "блін, коли завершилось сказання того файлу, я надала знову на запустити і пікрипили наступний файл, але того я не бачу, це нормально чи ні?"
- "вже пройшло 16 хв а прогрузилося 55%. Що я щу можу зробити поки воно грузиться ?"
- "я не зрозуміла, як робити чернетки коли файли не давантаженф"
- "а ти можеш написати, щось?"
- "я не розумію, що де скачувати"
- "тобто я правильно розумію, якщо я вставлю цей код, він сам мені завантажить необхідні файли?"
- "оце вони?"
- "як їх перенести та у яку папку"
- "що далі"
- "це scenario_2036.mdпродовж"
- "тобто мені видалити ой текст та вставити цей?"
- "все правильно"
- "українською відповідай мені"
- "так, давай готовий текст для AI_log.md"

## 3. What I did with the AI's output, and why
- Used the step-by-step guidance to open `00_data_audit_Great_Britain.ipynb` in Google Colab and upload the SPSS data files so I could audit Great Britain variables and waves without writing the initial inspection code from scratch.
- Created a new public personal GitHub repository (`AnaEsko/religion-in-europe-2036-uk`) rather than using a group repository, following the submission instructions so it can be accessed without an invitation.
- Drafted text materials while waiting for large `.sav` uploads to finish in order to save time before the deadline.
- Ran the Python cohort and 2036 forecast code for Great Britain (`S003 == 826`, `N = 11,549` valid rows), downloaded `gb_2036_forecast.csv`, `data_audit_report.txt`, and the `.ipynb` notebook, and uploaded them to the GitHub repository.
- Reviewed the 2036 forecast output and caught that `belonging` (`F024`) has missing values (`NaN`) in WVS 2022, which distorts raw linear extrapolation; therefore, I used the cohort-composition reference (`44.4%`) and analytical ranges in `scenario_2036.md`.

## 4. Claim checked against a named source
- Claim checked: The joint/integrated dataset workflow relies on the EVS trend file (`ZA7503_v3-0-0.sav`), the WVS trend file (`Trends_VS_1981_2022_Spss_v4_1.sav`), and the official SPSS merge syntax (`EVS_WVS_Merge Syntax_Spss_June2024.sps`), and for Great Britain (`S003 == 826`) `belonging` (`F024`) is missing (`NaN`) in the 2022 WVS wave while cohort replacement drives secularization across 1981–2022.
- Named source & verification: Checked against the attached dataset files, the `00_data_audit_Great_Britain.ipynb` notebook outputs (`11,549` valid Great Britain rows across `1981–2022`, cohort tables, and `F024` `NaN` count in WVS 2022), and `gb_2036_forecast.csv`.
