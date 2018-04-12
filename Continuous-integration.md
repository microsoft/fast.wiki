FAST-DNA uses [Travis CI](https://travis-ci.com/) as a service to automate the build and testing process.

The code review process requires at least two collaborators to approve and must past the build gate as configured in `.travis.yml` file. [Code climate](https://codeclimate.com/) is used to diagnose and report on code and test coverage.

```yaml
language: node_js
node_js:
  - "lts/*"
install:
  - npm install 
  - lerna bootstrap
dist: trusty
sudo: false
env:
  global:
    - CC_TEST_REPORTER_ID=08a773cb4ea5811add5a45e12873e5cd2634c005568705cc37abfd5217617a32
before_script:
  - curl -L https://codeclimate.com/downloads/test-reporter/test-reporter-latest-linux-amd64 > ./cc-test-reporter
  - chmod +x ./cc-test-reporter
  - ./cc-test-reporter before-build
script:
  - lerna run test
after_script:
  - ./cc-test-reporter format-coverage -t lcov after-build .exit $TRAVIS_TEST_RESULT
```
