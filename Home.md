## TODO
- [ ] Checkout new branch from rapid-dev and try to integrate auth0 or firebase for login
- [ ] Try deploying other Fastapi apps (with login), search github or other platforms for open-source repositories
- [ ] Clean/ refactor code
    - [x] review and merge rapid-dev
    - [ ] run https://pypi.org/project/black/ on main to clean the codebase
- [ ] Add tables for input device data (cheating detection feature)
    - [ ] search dummy mouse data to identify other necessary fields
    - [ ] create models
    - [ ] test crud using dummy mouse data from web
    - [ ] test api using ^
- [ ] Clean the quiz models, remove unnecessary fields, also see https://github.com/Iionsroar/inquizitor/issues/15
- [ ] Ponder: `read-answers endpoint, is it necessary?`
- [ ] Add Test utility for letting a student to answer stuff prior
- [ ] crud_quiz:: get_multi_by_participant:: return None for quiz["answers"] if due date has not yet passed
- [ ] Investigate JWT authentication via FastAPI [issue](https://github.com/Iionsroar/inquizitor/security/dependabot/2)
- [ ] Ponder what happens when a question is left unanswered? see `\inquizitor\inquizitor\tests\api\api_v1\test_answers.py`
- [ ] Ensure that quiz-user combination is unique, see `\inquizitor\inquizitor\api\api_v1\endpoints\quiz\quiz.py`
- [ ] Update factories (new model factory attributes), see `\inquizitor\inquizitor\tests\factories.py`

## INPUT DEVICE DATA
#### MODELS OUTLINE (FOR REVIEW)
*Attributes in common: quiz_id, student_id, attempt_id, question_id, timestamp
1. Blur (x-y coordinate)
2. Focus (x-y coordinate)
3. Copy (content)
4. Paste (content, location pasted)
5. Left-click 
6. Right-click
7. Double-click
* refer to thesis doc & frontend

## THESIS
- [ ] Search mouse-tracking/ mouse log/ mouse dynamics data
    - [Identifying potential cheaters by tracking their behaviors through mouse activities](https://data.mendeley.com/datasets/fxp4n6b7h5/2)
    - https://data.mendeley.com/datasets/r9zwb4tvg5/1
    - https://zenodo.org/record/3479756
    - https://data.mendeley.com/datasets/vznyfcx9xk/2
    - https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/H4UQ2R
    - https://www.impactcybertrust.org/dataset_view?idDataset=950
    - continue google dataset search: key=`mouse dynamics`
- [ ] Should users be unable to create accounts? Admin will create accounts from an email list instead (import)
- [ ] Should superusers and teachers also be able to answer a quiz for testing purposes?

## TRY
- [fastapi-users](https://github.com/fastapi-users/fastapi-users)
- [fastapi_login](https://github.com/MushroomMaula/fastapi_login)
- [fastapi: authx](https://github.com/yezz123/authx)
- [Migrations](https://alembic.sqlalchemy.org/en/latest/tutorial.html)

## DEPLOYING TO HEROKU
- https://dev.to/aurelmegn/how-to-deploy-poetry-based-fast-api-on-heroku-2hd6
    - https://github.com/sdkcodes/heroku-config
- https://devcenter.heroku.com/articles/procfile#procfile-naming-and-location
- https://devcenter.heroku.com/articles/heroku-postgresql#connecting-in-python
- https://stackoverflow.com/questions/62688256/sqlalchemy-exc-nosuchmoduleerror-cant-load-plugin-sqlalchemy-dialectspostgre
- https://devcenter.heroku.com/articles/git
- pyproject.toml: must specify exact python version, e.g. 3.9.6 instead of ^3.9
- `user not logged in`/`signature verification failed` when accessing secured resources (fastapi jwt auth), try:
    - [x] login, logout, login, transact
    - [ ] get_current_user > call Authorize first before db
    - [ ] unset jwt upon first login, similar to logout logic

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
- [x] add documentation to readme (either screenshot or convert interactive doc to html)
- [x] gitignore logs
