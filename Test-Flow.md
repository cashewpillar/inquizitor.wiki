### Quick tests (by team)
initial data w/o attempts: 
`heroku run python main.py initial-data --use-realistic-data=1 --has-attempts=0 --app inquizitor-test`

mock exam: `
heroku run python main.py add-exam mock-exam.txt --has-attempts=0 --blanks-case-sensitive=0 --app inquizitor-test`

accounts: 
`python main.py create-accounts team.csv inquizitor-test`

test case:
- parallel/ concurrent quiz answering
- web app check up 

### Test (by section)
wip