cd "/Users/artem/code/homework/4 COURSE/tpo/automation-project"

HEADLESS=false TIMEOUT_MS=30000 \
.venv/bin/pytest -s -q --clean-alluredir



npx --yes allure-commandline@2.34.1 generate allure-results --clean -o allure-report
npx --yes allure-commandline@2.34.1 open allure-report