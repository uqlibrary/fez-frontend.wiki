```
run a single test file to check if the tested file is covered
npm test -- --bail src/modules/SharedComponents/Toolbox/ReactHookForm/components/Controller.test.js --coverage --collectCoverageFrom="src/modules/SharedComponents/Toolbox/ReactHookForm/components/Controller.js"

run all
npm test -- --bail --coverage

run multiple files to cover one file
npm test -- "tests/**/*.test.js" --coverage --collectCoverageFrom="src/yourFile.js"
npm test -- --testPathPattern="file1.test.js|file2.test.js" --coverage --collectCoverageFrom="src/yourFile.js"
npm test -- --coverage --collectCoverageFrom="src/modules/SharedComponents/Toolbox/ReactHookForm/components/Controller.js" --verbose
npm test -- --findRelatedTests src/modules/SharedComponents/Toolbox/ReactHookForm/components/Controller.js
npm test -- path/to/test1.test.js path/to/test2.test.js --coverage

npm test -- /Users/uqqzeng2/test/fez-frontend/src/modules/SharedComponents/Meta/components/Meta.test.js --coverage
```