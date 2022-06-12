## TODO
- [ ] Cleaning/ refactoring
    - [x] Update question and quiz endpoints to use the new [Dependency](https://fastapi.tiangolo.com/tutorial/dependencies/#fastapi-plug-ins) functions
    - [x] branch `get-results-teacher` > `rapid-dev`
    - [ ] cleaning @ branch `rapid-dev` 
        - [x] pull main
        - [x] test GET "/quizzes/": crud.quiz.get_multi_by_participant: answers pulled doesn't come from the latest attempt'
        - [ ] review and refactor crud methods for each model
            - [ ] quiz
            - [x] attempt
            - [ ] question
            - [ ] choice
            - [x] answer
        - [ ] student: read answers: validate date accessed
        - [ ] main, rapid-dev, diff:
            1. get_attempt_and_link > if not attempt OR ATTEMPT.IS_DONE, else: store crud update return to attempt
            2. get_attempt > return annotation = models.QuizAttempt
- [x] add documentation to readme (either screenshot or convert interactive doc to html)
- [x] gitignore logs
- [ ] clean models
- [ ] Check out on JWT authentication via FastAPI [issue](https://github.com/Iionsroar/inquizitor/security/dependabot/2)
- [ ] Tables for input device data (cheating detection feature)
- [ ] [Migrations](https://alembic.sqlalchemy.org/en/latest/tutorial.html)
- [ ] What happens when a question is left unanswered? see `\inquizitor\inquizitor\tests\api\api_v1\test_answers.py`
- [ ] Ensure that quiz-user combination is unique, see `\inquizitor\inquizitor\api\api_v1\endpoints\quiz\quiz.py`
- [ ] Update factories (new model factory attributes), see `\inquizitor\inquizitor\tests\factories.py`
- [ ] https://pypi.org/project/black/


## THESIS
- [ ] Should users be unable to create accounts? Admin will create accounts from an email list instead (import)
- [ ] Should superusers and teachers also be able to answer a quiz for testing purposes?

## TRY
- [ ] [fastapi-users](https://github.com/fastapi-users/fastapi-users)
- [ ] [fastapi_login](https://github.com/MushroomMaula/fastapi_login)
- [ ] integrate with auth0 or firebase


## DEV

##### FASTAPI SHEET

- [path parameter types | data conversion | data parsing](https://fastapi.tiangolo.com/tutorial/path-params/#path-parameters-with-types)


##### SUBLIME3 SHEET

- [vertical split](https://forum.sublimetext.com/t/how-to-split-window-vertically/3652/2) USE: alt+shift+8
- [google search](https://www.google.com/search?q=sublime+text+split+screen+vertically&oq=sublime+text+split+screen+vertically&aqs=chrome..69i57j0l2j0i22i30l7.7151j0j7&sourceid=chrome&ie=UTF-8)
- [switch editor window](https://stackoverflow.com/questions/38447486/in-sublime-how-to-switch-between-panels-in-a-2-column-view/38447556)
- [space to tabs](https://stackoverflow.com/questions/22529265/sublime-text-3-convert-spaces-to-tabs)

##### GIT

- `git clone Work:username/repo.git`

##### REFERENCES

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