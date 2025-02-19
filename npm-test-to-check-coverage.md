```
run a single test file to check if the tested file is covered
npm test -- --bail src/modules/SharedComponents/Toolbox/ReactHookForm/components/Controller.test.js --coverage --collectCoverageFrom="src/modules/SharedComponents/Toolbox/ReactHookForm/components/Controller.js"

run all to check if one file is covered
npm test -- --bail --coverage --collectCoverageFrom="src/modules/SharedComponents/Toolbox/ReactHookForm/components/Controller.js" --verbose

run all
npm test -- --bail --coverage

run multiple files to cover one file
npm test -- "tests/**/*.test.js" --coverage --collectCoverageFrom="src/yourFile.js"
npm test -- --testPathPattern="file1.test.js|file2.test.js" --coverage --collectCoverageFrom="src/yourFile.js"
npm test -- --findRelatedTests src/modules/SharedComponents/Toolbox/ReactHookForm/components/Controller.js
npm test -- path/to/test1.test.js path/to/test2.test.js --coverage

npm test -- /Users/uqqzeng2/test/fez-frontend/src/modules/SharedComponents/Meta/components/Meta.test.js --coverage
```

After run the command, check coverage/jest/index.html