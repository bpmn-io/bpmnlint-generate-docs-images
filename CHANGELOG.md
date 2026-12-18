# Changelog

All notable changes to [bpmnlint-generate-docs-images](https://github.com/bpmn-io/bpmnlint-generate-docs-images) are documented here. We use [semantic versioning](http://semver.org/) for releases.

## Unreleased

___Note:__ Yet to be released changes appear here._

* `DEPS`: update to `bpmn-js@18.33.1`
* `DEPS`: update to `rollup@4.69.3`
* `DEPS`: update to `which@7.0.0`
* `CHORE`: use Node built-in `fs.globSync`
* `DEPS`: drop `tiny-glob`

### Breaking Changes

* Node 24 is required to use this tool. Make sure to update.

## 1.4.0

* `FEAT`: document command line options in `--help`  ([#5](https://github.com/bpmn-io/bpmnlint-generate-docs-images/pull/5))
* `FEAT`: add optional verbose logging ([#5](https://github.com/bpmn-io/bpmnlint-generate-docs-images/pull/5))
* `FIX`: build in `node_modules/.cache` of the plug-in project to support sandboxed browsers ([#5](https://github.com/bpmn-io/bpmnlint-generate-docs-images/pull/5))
* `FIX`: clean up working directory on setup errors ([#5](https://github.com/bpmn-io/bpmnlint-generate-docs-images/pull/5))

## 1.3.0

* `FEAT`: use system installed Chrome (or Chromium) for image generation ([#3](https://github.com/bpmn-io/bpmnlint-generate-docs-images/pull/3))
* `DEPS`: replace `puppeteer` with `puppeteer-core`
* `DEPS`: update to `bpmn-js@18.31.1`
* `DEPS`: update to `bpmn-js-bpmnlint@0.25.0`
* `DEPS`: update to  `bpmnlint@12.0.0`

## 1.2.0

* `DEPS`: update to `bpmn-js@18.11.0`
* `DEPS`: update to `bpmn-js-bpmnlint@0.24.0`

## 1.1.0

* `DEPS`: update `rollup@4.56.0` dependencies
* `DEPS`: update to `@rollup/plugin-commonjs@29.0.0`
* `DEPS`: update to `@rollup/plugin-node-resolve@16.0.3`
* `DEPS`: update to `bpmn-js@18.10.1`

## 1.0.0

* `FEAT`: add ability to customize working directory
* `FIX`: correctly reset of viewbox on consecutive renders
* `FIX`: correctly render overlay markers
* `DEPS`: make `bpmnlint` and `puppeteer` peer dependencies ([#2](https://github.com/bpmn-io/bpmnlint-generate-docs-images/pull/2))
* `DEPS`: update to `bpmnlint@11`
* `DEPS`: update to `bpmn-js@18.1.0`
* `DEPS`: update to `bpmn-js-bpmnlint@0.22`
* `DEPS`: update to `puppeteer@23`
* `DEPS`: update to `rollup@4`

## 0.4.0

* `DEPS`: update to `bpmn-js-bpmnlint@0.21.0`
* `DEPS`: update to `bpmn-js@13.2.0`
* `DEPS`: update to `bpmnlint@8.3.0`

## 0.3.2

* `FIX`: correct captured viewport

## 0.3.1

* `CHORE`: execute in temporary directory
* `FIX`: make work locally to `bpmnlint`
* `DEPS`: update to `bpmn-js-bpmnlint@0.20.1`
* `DEPS`: update to `rollup-plugin-bpmnlint@0.4.1`

## 0.3.0

* `DEPS`: update dependencies

## 0.2.0

* `DEPS`: update to `bpmn-js-bpmnlint@0.13` visualizations
* `FIX`: correct image height computation

## 0.1.2

* `CHORE`: expose version

## 0.1.1

* `FIX`: expose bin

## 0.1.0

_Initial version_