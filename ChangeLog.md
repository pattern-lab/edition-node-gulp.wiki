<!--###### vX.X.X
WIP on `dev` not yet released
- [ ] [WORK] Link | @credit
- [ ] [WORK] Link | @credit 
<h2></h2>
-->

WIP on `dev-2.0` not yet released
- [X] [DEL] [Removed pattern states from patternlab-config.json](https://github.com/pattern-lab/edition-node-gulp/pull/96) | @benhalverson 
<h2></h2>

###### v1.4.0
March 10th, 2017
- [X] CHG: [allow es6 syntax; make the build() function return a promise to support async building](https://github.com/pattern-lab/edition-node-gulp/commit/75fe2c543d2234521bcef0f2235bc9a930f9aa5e) | @geoffp
- [X] CHG: [support both async and sync versions of pattern lab](https://github.com/pattern-lab/edition-node-gulp/commit/300887a4be9aacedd4f99afa10c19dbaa8a344c5) | @geoffp
- [X] CHG: [Improve watcher reliability](https://github.com/pattern-lab/edition-node-gulp/commit/f8b33def83951a549a04390f21c0a02f4b14da97) | @geoffp
- [X] ADD: [add 'npm start' script, making global gulp optional](https://github.com/pattern-lab/edition-node-gulp/commit/fd287de88fa50e63556c4baa87e4f8487cae8a50) | @geoffp
- [X] ADD: [watch for JS files changes](https://github.com/pattern-lab/edition-node-gulp/commit/9db56a0f438cd88ba7e7d9564aec2d216d70acc3) | @geoffp
- [x] FIX [Remove console.log from gulpfile](https://github.com/pattern-lab/edition-node-gulp/commit/c68b022095d5b488d0ffdcf7b08f62c69486a2fe) | @bmuenzenmeyer

<h2></h2>

###### v1.3.4
November 5th, 2016
- [X] [RE-FIX] [File copies failing on Windows globs, resolve path with proper concatenation of globs and watches](https://github.com/pattern-lab/edition-node-gulp/issues/85) | @bmuenzenmeyer

<h2></h2>

###### v1.3.3
November 2nd, 2016
- [X] [FIX] [File copies failing on Windows globs](https://github.com/pattern-lab/edition-node-gulp/issues/85) | @bmuenzenmeyer

<h2></h2>

###### v1.3.2
September 27th, 2016
- [X] [FIX] [Postinstall error prevents use of edition-node-gulp as a dependency](https://github.com/pattern-lab/edition-node-gulp/issues/79) | @bmuenzenmeyer
- [X] [ADD] [add npm script to run local gulp](https://github.com/pattern-lab/edition-node-gulp/issues/76) | @amaldare93

<h2></h2>

###### v1.3.1
August 25th, 2016
- [X] [FIX] [File changes sometimes cause double reloads]() | @bmuenzenmeyer

<h2></h2>

###### v1.3.0
August 16th, 2016
- [X] [ADD] [Add default output file suffixes](https://github.com/pattern-lab/edition-node-gulp/commit/7d6effc85f1cb3ccde234d50f38ca4ba3c3a957a) | @bmuenzenmeyer
- [X] [ADD] [Dodge underscore bug by default](https://github.com/pattern-lab/edition-node-gulp/pull/71) | @geoffp
- [X] [ADD] [Added notes about running with local gulp to the README](https://github.com/pattern-lab/edition-node-gulp/pull/72/commits/585736d324e51158dab7e7373a738a26e5851bc6) | @bmuenzenmeyer
- [X] [ADD] [Added postinstall hook to install found starterkit](https://github.com/pattern-lab/edition-node-gulp/pull/72/commits/83aceae6d61faf897cfd7f6d811693f8b4c248f0) | @bmuenzenmeyer


<h2></h2>

###### v1.2.4
July 13th, 2016

- [x] [CHG] [Determine what to ship inside source](https://github.com/pattern-lab/edition-node-gulp/issues/34) | @bmuenzenmeyer
- [x] [CHG] [Readme updates for commands and install](https://github.com/pattern-lab/edition-node-gulp/pull/59/commits/a307332edd2f7fdf83ea093b26c84c3db9add971) | @bmuenzenmeyer

<h2></h2>

###### v1.2.3
June 23rd, 2016

- [x] [FIX] [Fix gulp task omission and recursive image copy glob](https://github.com/pattern-lab/edition-node-gulp/pull/53/commits/fee91460f5014dcae3f72e9b97ebff2af321ca86) | @bmuenzenmeyer

<h2></h2>

###### v1.2.2
June 22nd, 2016

- [x] [FIX] [Update defaultShowPatternInfo config to false per spec](https://github.com/pattern-lab/edition-node-gulp/commit/43be5d1d236d21a22a32b770cfd5b6510e5db996) | @bmuenzenmeyer

<h2></h2>

###### v1.2.1
June 21st, 2016

- [x] [CHG] [Updated shared assets to use npm registered packages](https://github.com/pattern-lab/edition-node-gulp/pull/50/commits/d36fa330e3f9db8defb4c334c36434afee249fde) | @bmuenzenmeyer

<h2></h2>

###### v1.2.0
June 21st, 2016

- [x] [CHG] [Updated dependencies to core 2.0.0, shared assets 3.0.0](https://github.com/pattern-lab/edition-node-gulp/commit/c0e534583b01f0e4e7207945302ad3f9382c6eca) | @bmuenzenmeyer

<h2></h2>

###### v1.1.0
June 20th, 2016

- [x] [DEL] [Removed dead code from gulpfile](https://github.com/pattern-lab/edition-node-gulp/issues/42) | @bmuenzenmeyer
- [x] [CHG] Converted gullpfile to gulp 4 syntax | @bmuenzenmeyer, heavily indebted to [this PR example code](https://github.com/iamsankalp/foundation-emails-template/blob/376d651a6d4052a26a848562f7b288d3971d2a82/gulpfile.babel.js)
- [x] [DEL] [Remove old configuration entries](https://github.com/pattern-lab/edition-node-gulp/issues/45) | @bmuenzenmeyer
- [x] [ADD] Added a callback on `gulp patternlab:serve` | @bmuenzenmeyer
- [x] [ADD] [Added support for `defaultShowPatternInfo`](https://github.com/pattern-lab/edition-node-gulp/commit/c17c873c84b1646dd624cc15dba04cfabce52059) | @bmuenzenmeyer
- [x] [ADD] [Added support for `pattern-scaffolding.css`](https://github.com/pattern-lab/edition-node-gulp/commit/63dc67803cce0bbe23f930c88a7d832b2c2ec81f) | @bmuenzenmeyer


<h2></h2>
