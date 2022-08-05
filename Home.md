## TODO
Open issues for these:
- [ ] Check if test case is present for deleting records with relationships (ALL models)
- [ ] Create enhancement request at kweeznuts repository: loading screen (progress bar/ circle icon or smth) for longer transactions
- [ ] Delete `heroku` branch and move config files to github gist (?) - the snippet thing, then link here at wiki new page `Deploying to Heroku`

When done with issues & pull requests:

\* Cleaning code, perfectionist-type agenda, I resolve to not do these
- [ ] Update all methods that use factories to get object itself as input instead  of id
- [ ] Update all CRUD methods to use sqlalchemy join method instead of so much customizations (see quiz_action crud)
- [ ] Rename to inquizitor-ai? see https://namae.dev/
- [ ] Organize: https://fastapi.tiangolo.com/tutorial/path-operation-configuration/#tags-with-enums
- [ ] Clean existing tests, divide into crud tests and api tests
- [ ] Ponder: `read-answers endpoint, is it necessary?`
- [ ] Add Test utility for letting a student to answer stuff prior
- [ ] crud_quiz:: get_multi_by_participant:: return None for quiz["answers"] if due date has not yet passed
- [ ] Investigate JWT authentication via FastAPI [issue](https://github.com/Iionsroar/inquizitor/security/dependabot/2)
- [ ] Ponder what happens when a question is left unanswered? see `\inquizitor\inquizitor\tests\api\api_v1\test_answers.py`
- [ ] Ensure that quiz-user combination is unique, see `\inquizitor\inquizitor\api\api_v1\endpoints\quiz\quiz.py`
- [ ] Update factories (new model factory attributes), see `\inquizitor\inquizitor\tests\factories.py`

## THESIS
- [ ] Should users be unable to create accounts? Admin will create accounts from an email list instead (import)
- [ ] Should superusers and teachers also be able to answer a quiz for testing purposes?

## TRY
- [fastapi-users](https://github.com/fastapi-users/fastapi-users)
- [fastapi_login](https://github.com/MushroomMaula/fastapi_login)
- [fastapi: authx](https://github.com/yezz123/authx)
- [Migrations](https://alembic.sqlalchemy.org/en/latest/tutorial.html)

## FASTAPI
- https://github.com/awtkns/fastapi-crudrouter
- https://github.com/dmontagu/fastapi-utils


## DEPLOYING TO HEROKU
- https://dev.to/aurelmegn/how-to-deploy-poetry-based-fast-api-on-heroku-2hd6
    - https://github.com/sdkcodes/heroku-config
- https://devcenter.heroku.com/articles/procfile#procfile-naming-and-location
- https://devcenter.heroku.com/articles/heroku-postgresql#connecting-in-python
- https://stackoverflow.com/questions/62688256/sqlalchemy-exc-nosuchmoduleerror-cant-load-plugin-sqlalchemy-dialectspostgre
- https://devcenter.heroku.com/articles/git
- pyproject.toml: must specify exact python version, e.g. 3.9.6 instead of ^3.9


## DEV

- [HTTPie](https://github.com/httpie/httpie): user-friendly command-line HTTP client for the API era
- [Black](https://black.vercel.app/): uncompromising Python code formatter, makes code review faster by producing the smallest diffs possible

**SUBLIME3**

- [vertical split](https://forum.sublimetext.com/t/how-to-split-window-vertically/3652/2) USE: alt+shift+8
- [switch editor window](https://stackoverflow.com/questions/38447486/in-sublime-how-to-switch-between-panels-in-a-2-column-view/38447556)

**GIT**

- `git clone Work:username/repo.git`

**REFERENCES**

- [Quiz API](https://quizapi.io/docs/1.0/endpoints)
- [Django quiz app](https://data-flair.training/blogs/create-quiz-application-python-django/)
- [Django quiz app 2](https://techvidvan.com/tutorials/quiz-web-app-python-django/)
- [Google search](https://www.google.com/search?q=python+models+for+quiz+taking&oq=python+models+for+quiz+taking&aqs=chrome..69i57.6841j0j7&sourceid=chrome&ie=UTF-8)
- [Quiz models](https://github.com/learningequality/kolibri/blob/release-v0.15.x/kolibri/core/exams/models.py)
- Canvas [Quizzes](https://canvas.instructure.com/doc/api/quizzes.html#method.quizzes/quizzes_api.index), [Quiz Questions](https://canvas.instructure.com/doc/api/quiz_questions.html), [Poll Choices](https://canvas.instructure.com/doc/api/poll_choices.html)
- searching...
    - [github query: quiz, python](https://github.com/topics/quiz?l=python)
    - [github query: quiz api, python](https://github.com/search?l=Python&p=3&q=quiz+api&type=Repositories)
    - [github topic: api](https://github.com/topics/api?l=python)


# ARCHIVE
## TODO
- [ ] Cleaning/ refactoring
    - [x] Update question and quiz endpoints to use the new [Dependency](https://fastapi.tiangolo.com/tutorial/dependencies/#fastapi-plug-ins) functions
    - [x] branch `get-results-teacher` > `rapid-dev`
        - [x] pull main
        - [x] test GET "/quizzes/": crud.quiz.get_multi_by_participant: answers pulled doesn't come from the latest attempt'
        - [x] review and refactor crud methods for each model
    - [x] review and merge rapid-dev
    - [x] run https://pypi.org/project/black/ on main to clean the codebase
- [x] add documentation to readme (either screenshot or convert interactive doc to html)
- [x] gitignore logs
- [x] Add initial-data option to get real-world quiz data from available APIs (and note to user that it requires internet connection)
    
## Data sources that might contain useful input device data:
  - [Identifying potential cheaters by tracking their behaviors through mouse activities](https://data.mendeley.com/datasets/fxp4n6b7h5/2)
  - https://data.mendeley.com/datasets/r9zwb4tvg5/1
  - https://zenodo.org/record/3479756
  - https://data.mendeley.com/datasets/vznyfcx9xk/2
  - https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/H4UQ2R
  - https://www.impactcybertrust.org/dataset_view?idDataset=950
  - continue google dataset search: key=`mouse dynamics`

## Outline of models for input device data:
Fields in common: quiz_id, student_id, attempt_id, question_id, timestamp
Models and their respective fields:
1. **Blur:** ~~x-y coordinate~~
2. **Focus:**  ~~x-y coordinate~~
3. **Copy:** ~~content~~
4. **Paste:** ~~content, location pasted~~
5. **Left-click** 
6. **Right-click**
7. **Double-click**