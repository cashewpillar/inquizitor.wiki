## TODO
- [ ] Heroku: connect to postgres by setting `heroku.yml` job's env to use secret postgres uri
    - ALSO MOVE --build to docker options
        ![image](https://user-images.githubusercontent.com/65220389/184382971-01ce52f5-fd8e-450d-9cec-cfed678b5376.png)
    - OPTIONS:
        - 
    - REFS:
        - https://devcenter.heroku.com/articles/connecting-heroku-postgres#connection-permissions
        - https://devcenter.heroku.com/categories/heroku-postgres
    - https://stackoverflow.com/questions/41804507/h14-error-in-heroku-no-web-processes-running
    - https://dev.to/analythium/deploying-shiny-apps-to-heroku-with-docker-and-github-actions-2687
    - https://devcenter.heroku.com/articles/local-development-with-docker-compose
- [ ] [Cannot Proceed: Card Problems] Deploy
    - [ ] Continuous Delivery to Azure (using student plan)
- [ ] Read on [Semantic Versioning](https://semver.org/) conventions.
- [ ] Check if test case is present for deleting records with relationships (ALL models)
- [ ] Create enhancement request at kweeznuts repository: loading screen (progress bar/ circle icon or smth) for longer transactions

Cleaning code, perfectionist-type agenda, I resolve to not do these:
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


## DEV

- [HTTPie](https://github.com/httpie/httpie): user-friendly command-line HTTP client for the API era
- [Black](https://black.vercel.app/): uncompromising Python code formatter, makes code review faster by producing the smallest diffs possible

**SUBLIME3**

- [vertical split](https://forum.sublimetext.com/t/how-to-split-window-vertically/3652/2) USE: alt+shift+8
- [switch editor window](https://stackoverflow.com/questions/38447486/in-sublime-how-to-switch-between-panels-in-a-2-column-view/38447556)

**GIT**

- `git clone Work:username/repo.git`

**REFERENCES**

- [Full Stack FastAPI PostgreSQL Boilerplate](https://github.com/tiangolo/full-stack-fastapi-postgresql)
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