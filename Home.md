## TODO
- [ ] Make a list of actual commands to be ran on staging/ production
- [ ] Read on [Semantic Versioning](https://semver.org/) conventions.
- [ ] Check if test case is present for deleting records with relationships (ALL models)
- [ ] Create enhancement request at kweeznuts repository: loading screen (progress bar/ circle icon or smth) for longer transactions

## Data Collection Environment Guidelines
- run initial-data
- reset password for first admin, teacher and student
- add mock exam `--has-attempts=0`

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

## Routing Stuff
- Starlette
https://github.com/encode/starlette/issues/1008
https://github.com/encode/starlette/pull/1010
https://github.com/tiangolo/fastapi/issues/1127
https://www.starlette.io/responses/#redirectresponse
https://www.starlette.io/responses/
https://www.starlette.io/requests/
https://www.uvicorn.org/settings/#http
- FastAPI
https://github.com/tiangolo/fastapi/issues/731
https://github.com/tiangolo/fastapi/issues/2060
https://fastapi.tiangolo.com/tutorial/middleware/?h=starlette#create-a-middleware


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