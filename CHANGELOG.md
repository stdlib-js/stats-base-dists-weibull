# CHANGELOG

> Package changelog.

<section class="release" id="unreleased">

## Unreleased (2026-12-18)

<section class="bug-fixes">

### Bug Fixes

-   [`ebec084`](https://github.com/stdlib-js/stdlib/commit/ebec0844648d51499375251f2da71a7016528245) - clamp only the upper bound and clean-up [(#16108)](https://github.com/stdlib-js/stdlib/pull/16108)
-   [`93d712b`](https://github.com/stdlib-js/stdlib/commit/93d712b9f648a28afc6f039173a3715139a90991) - update parameter names [(#12487)](https://github.com/stdlib-js/stdlib/pull/12487)

</section>

<!-- /.bug-fixes -->

<section class="issues">

### Closed Issues

This release closes the following issue:

[#16662](https://github.com/stdlib-js/stdlib/issues/16662)

</section>

<!-- /.issues -->

<section class="commits">

### Commits

<details>

-   [`a1eca36`](https://github.com/stdlib-js/stdlib/commit/a1eca36eb3093945fa9effd483177707a7cdbece) - **chore:** clean-up [(#17439)](https://github.com/stdlib-js/stdlib/pull/17439) _(by Philipp Burckhardt)_
-   [`1ef3972`](https://github.com/stdlib-js/stdlib/commit/1ef39729f9eeca955397a0d19ca273e227f62c05) - **refactor:** use `constants/float64/nan` in `stats/base/dists/weibull/mean` [(#17288)](https://github.com/stdlib-js/stdlib/pull/17288) _(by Ippili Chinmayi)_
-   [`a27a6f8`](https://github.com/stdlib-js/stdlib/commit/a27a6f8cdc8bc1b6cc981d3177f43de2b5eee68e) - **chore:** add keyword [(#12942)](https://github.com/stdlib-js/stdlib/pull/12942) _(by Philipp Burckhardt, Athan Reines)_
-   [`757c4d1`](https://github.com/stdlib-js/stdlib/commit/757c4d1c37442bd048bff1ce2aabe3fdd7ff11e7) - **chore:** fix JavaScript lint errors [(#16672)](https://github.com/stdlib-js/stdlib/pull/16672) _(by Kartik)_
-   [`09f03dd`](https://github.com/stdlib-js/stdlib/commit/09f03dd17ff939ee738b0cf1f08bdd7b07a3ea0b) - **docs:** fix typo [(#16524)](https://github.com/stdlib-js/stdlib/pull/16524) _(by ItsAbir005)_
-   [`7349dff`](https://github.com/stdlib-js/stdlib/commit/7349dffeddd90289879f06e70acc1be8544af75b) - **style:** add missing whitespace [(#16507)](https://github.com/stdlib-js/stdlib/pull/16507) _(by Philipp Burckhardt)_
-   [`ebec084`](https://github.com/stdlib-js/stdlib/commit/ebec0844648d51499375251f2da71a7016528245) - **fix:** clamp only the upper bound and clean-up [(#16108)](https://github.com/stdlib-js/stdlib/pull/16108) _(by Philipp Burckhardt)_
-   [`72cf0ed`](https://github.com/stdlib-js/stdlib/commit/72cf0edb51bfc20fe9b644fb64de03242f01966d) - **docs:** fix incorrect return annotations [(#15830)](https://github.com/stdlib-js/stdlib/pull/15830) _(by anee3)_
-   [`f6d1d43`](https://github.com/stdlib-js/stdlib/commit/f6d1d439a1dd948313f43e8428a30e6ff5565975) - **test:** migrate `stats/base/dists/weibull/logpdf` to ULP-based assertions [(#15906)](https://github.com/stdlib-js/stdlib/pull/15906) _(by Philipp Burckhardt)_
-   [`77a8a34`](https://github.com/stdlib-js/stdlib/commit/77a8a34619c64b448153b33f4665039384a4ff32) - **test:** migrate `stats/base/dists/weibull/variance` to ULP-based assertions [(#15634)](https://github.com/stdlib-js/stdlib/pull/15634) _(by Athan Reines)_
-   [`5c4b613`](https://github.com/stdlib-js/stdlib/commit/5c4b61336167ea0936140e859f85df7f52278e63) - **docs:** update descriptions and clean-up [(#15625)](https://github.com/stdlib-js/stdlib/pull/15625) _(by Philipp Burckhardt)_
-   [`8617b66`](https://github.com/stdlib-js/stdlib/commit/8617b6668b72b7163d92521b932c2346c855ca8b) - **test:** migrate `stats/base/dists/weibull/mode` to ULP-based assertions [(#15513)](https://github.com/stdlib-js/stdlib/pull/15513) _(by Athan Reines)_
-   [`57344d1`](https://github.com/stdlib-js/stdlib/commit/57344d1f1e98fdb14b705d83b6127dbb9173bbbe) - **test:** migrate `stats/base/dists/weibull/kurtosis` to ULP-based assertions [(#15516)](https://github.com/stdlib-js/stdlib/pull/15516) _(by Athan Reines)_
-   [`d3e9d24`](https://github.com/stdlib-js/stdlib/commit/d3e9d24323e6906c156d5401640fd692b854d135) - **test:** migrate `stats/base/dists/weibull/skewness` to ULP-based assertions [(#15484)](https://github.com/stdlib-js/stdlib/pull/15484) _(by Athan Reines)_
-   [`d3eaad3`](https://github.com/stdlib-js/stdlib/commit/d3eaad35f633c731ce8112190d74bb2a7577e1e8) - **chore:** clean-up [(#15039)](https://github.com/stdlib-js/stdlib/pull/15039) _(by Philipp Burckhardt, Athan Reines)_
-   [`073ca76`](https://github.com/stdlib-js/stdlib/commit/073ca761419f477f51a467b39b41f42a36572e91) - **test:** migrate `stats/base/dists/weibull/median` to ULP-based assertions [(#15182)](https://github.com/stdlib-js/stdlib/pull/15182) _(by Philipp Burckhardt)_
-   [`f4d9f74`](https://github.com/stdlib-js/stdlib/commit/f4d9f7451504614a2b12f5c1040f354805ac99f7) - **test:** migrate `stats/base/dists/weibull/quantile` to ULP-based assertions [(#14917)](https://github.com/stdlib-js/stdlib/pull/14917) _(by Aryan kumar)_
-   [`88fd76a`](https://github.com/stdlib-js/stdlib/commit/88fd76a1ce8fdef1b882b425aeb93f5ea36fa9b7) - **test:** migrate `stats/base/dists/weibull/pdf` to ULP-based assertions [(#14852)](https://github.com/stdlib-js/stdlib/pull/14852) _(by Athan Reines)_
-   [`74233c5`](https://github.com/stdlib-js/stdlib/commit/74233c5624bb34ae4f69680fd44b214848c8b6b5) - **test:** migrate `stats/base/dists/weibull/mean` to ULP-based assertions [(#14810)](https://github.com/stdlib-js/stdlib/pull/14810) _(by Philipp Burckhardt)_
-   [`efb4fd2`](https://github.com/stdlib-js/stdlib/commit/efb4fd28f74b135b473299c7d4b5bf534f84bce4) - **test:** migrate `stats/base/dists/weibull/entropy` to ULP-based assertions [(#14543)](https://github.com/stdlib-js/stdlib/pull/14543) _(by Athan Reines)_
-   [`b22739d`](https://github.com/stdlib-js/stdlib/commit/b22739dd49f02b1b641d65320cec1a8e49815e23) - **test:** migrate `stats/base/dists/weibull/stdev` to ULP-based assertions [(#14469)](https://github.com/stdlib-js/stdlib/pull/14469) _(by Athan Reines)_
-   [`295bef4`](https://github.com/stdlib-js/stdlib/commit/295bef4be4f92fbbd50f58a52d474fea9610381b) - **test:** migrate `stats/base/dists/weibull/cdf` to ULP-based assertions [(#14281)](https://github.com/stdlib-js/stdlib/pull/14281) _(by Athan Reines)_
-   [`ed143dc`](https://github.com/stdlib-js/stdlib/commit/ed143dcf897b1fe7309d1686ee63ce605e3f545a) - **chore:** add keyword [(#14181)](https://github.com/stdlib-js/stdlib/pull/14181) _(by Philipp Burckhardt, Athan Reines)_
-   [`5ee4874`](https://github.com/stdlib-js/stdlib/commit/5ee48744ae9c4ba3a46ee2d4aa27a1ffb7362332) - **test:** migrate `stats/base/dists/weibull/logcdf` to ULP-based assertions [(#14109)](https://github.com/stdlib-js/stdlib/pull/14109) _(by Athan Reines)_
-   [`ca49ceb`](https://github.com/stdlib-js/stdlib/commit/ca49ceb1e17979e0ecb77bc50dedd14b7515b46f) - **refactor:** rename internal variable [(#13167)](https://github.com/stdlib-js/stdlib/pull/13167) _(by Philipp Burckhardt)_
-   [`77195c3`](https://github.com/stdlib-js/stdlib/commit/77195c343d9d48e264a58f8ec213d0df53ca7317) - **docs:** update namespace table of contents [(#12835)](https://github.com/stdlib-js/stdlib/pull/12835) _(by stdlib-bot)_
-   [`cae5335`](https://github.com/stdlib-js/stdlib/commit/cae53357950b4c389b0020878c268995cd79d222) - **docs:** propagate develop fixes to sibling packages [(#12736)](https://github.com/stdlib-js/stdlib/pull/12736) _(by Philipp Burckhardt)_
-   [`93d712b`](https://github.com/stdlib-js/stdlib/commit/93d712b9f648a28afc6f039173a3715139a90991) - **fix:** update parameter names [(#12487)](https://github.com/stdlib-js/stdlib/pull/12487) _(by Philipp Burckhardt)_
-   [`f59b324`](https://github.com/stdlib-js/stdlib/commit/f59b324c3c652580e17c4c4baae8168faab8af8c) - **docs:** fix typos and copy-paste errors in `stats` TypeScript declarations [(#12482)](https://github.com/stdlib-js/stdlib/pull/12482) _(by Philipp Burckhardt, Athan Reines)_
-   [`6a4d961`](https://github.com/stdlib-js/stdlib/commit/6a4d9614841138f791bfad6fc7d694dffff81a6c) - **docs:** propagate recent doc fixes across `stats/base/dists/*` [(#11815)](https://github.com/stdlib-js/stdlib/pull/11815) _(by Philipp Burckhardt)_
-   [`f24fece`](https://github.com/stdlib-js/stdlib/commit/f24fece54fb56b188cf8052c45d9b7c3de79c9fb) - **chore:** add missing keyword [(#11766)](https://github.com/stdlib-js/stdlib/pull/11766) _(by Philipp Burckhardt)_
-   [`187e141`](https://github.com/stdlib-js/stdlib/commit/187e141098635f0f2edf0f6f1289e06473ae7fcd) - **chore:** add missing `npm` engine constraint to `stats/base/dists/*/ctor` [(#11686)](https://github.com/stdlib-js/stdlib/pull/11686) _(by Philipp Burckhardt)_
-   [`86e456b`](https://github.com/stdlib-js/stdlib/commit/86e456b4797c0520c1b019037bf18c6cca629a0c) - **docs:** fix incorrect return annotation in `stats/base/dists/weibull/pdf` [(#11119)](https://github.com/stdlib-js/stdlib/pull/11119) _(by Om-A-osc)_
-   [`cd05946`](https://github.com/stdlib-js/stdlib/commit/cd05946c9680de3ec0a5f3d4f67020f7ab71b03e) - **docs:** fix incorrect return annotation in `stats/base/dists/weibull/logcdf` [(#11118)](https://github.com/stdlib-js/stdlib/pull/11118) _(by Om-A-osc)_
-   [`de1b9a2`](https://github.com/stdlib-js/stdlib/commit/de1b9a2315bb6d25e755bf63979be4b561e220b8) - **docs:** fix incorrect return value in C usage section `weibull/logpdf` [(#10956)](https://github.com/stdlib-js/stdlib/pull/10956) _(by Om-A-osc)_
-   [`9604482`](https://github.com/stdlib-js/stdlib/commit/9604482fa07f495e6438b564910f6c3ba3185fb6) - **docs:** fix incorrect return value in C usage section `weibull/pdf` [(#10957)](https://github.com/stdlib-js/stdlib/pull/10957) _(by Om-A-osc)_
-   [`0b92622`](https://github.com/stdlib-js/stdlib/commit/0b92622d558b78f814f4b9d6cc646c33e7d109c9) - **docs:** fix C example codeblock in `stats/base/dists/weibull/kurtosis/README.md` [(#10939)](https://github.com/stdlib-js/stdlib/pull/10939) _(by Om-A-osc)_
-   [`f38e8a7`](https://github.com/stdlib-js/stdlib/commit/f38e8a7b433e0e9888eb57c83f4374073089ad85) - **docs:** clean-up parameters in Julia fixtures scripts _(by Philipp Burckhardt)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 8 people contributed to this release. Thank you to the following contributors:

-   Aryan kumar
-   Athan Reines
-   Ippili Chinmayi
-   ItsAbir005
-   Kartik
-   Om-A-osc
-   Philipp Burckhardt
-   anee3

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.3.1">

## 0.3.1 (2026-02-08)

<section class="commits">

### Commits

<details>

-   [`186140c`](https://github.com/stdlib-js/stdlib/commit/186140c35eeb2285177275b7c4027f95406d444a) - **bench:** update random value generation [(#9991)](https://github.com/stdlib-js/stdlib/pull/9991) _(by Harsh Yadav)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 1 person contributed to this release. Thank you to this contributor:

-   Harsh Yadav

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.3.0">

## 0.3.0 (2026-01-30)

<section class="features">

### Features

-   [`ff1dbe2`](https://github.com/stdlib-js/stdlib/commit/ff1dbe2dc6fcdbfd83b50f31655adbdbc1cc7681) - add C implementation for `stats/base/dists/weibull/quantile` [(#4233)](https://github.com/stdlib-js/stdlib/pull/4233)
-   [`56acda8`](https://github.com/stdlib-js/stdlib/commit/56acda846178ab2d33c4ffd73f082d5066873723) - add C implementation for stats/base/dists/weibull/skewness [(#4053)](https://github.com/stdlib-js/stdlib/pull/4053)
-   [`3fea614`](https://github.com/stdlib-js/stdlib/commit/3fea61418de659faf20b732fafbbbda7c44dd950) - add C implementation for `stats/base/dists/weibull/stdev` [(#4113)](https://github.com/stdlib-js/stdlib/pull/4113)
-   [`3cde5b5`](https://github.com/stdlib-js/stdlib/commit/3cde5b5f79b66613517870b6afedbeda6f93e0bc) - add C implementation for `stats/base/dists/weibull/mgf` [(#4321)](https://github.com/stdlib-js/stdlib/pull/4321)
-   [`1905832`](https://github.com/stdlib-js/stdlib/commit/19058322e8051dc8352ee03df2bba05c07969aa2) - add C implementation for `stats/base/dists/weibull/kurtosis` [(#4068)](https://github.com/stdlib-js/stdlib/pull/4068)
-   [`30e8533`](https://github.com/stdlib-js/stdlib/commit/30e8533310749ffda95559be84bb9155288a96fd) - add C implementation for `stats/base/dists/weibull/entropy` [(#4109)](https://github.com/stdlib-js/stdlib/pull/4109)
-   [`db56bf5`](https://github.com/stdlib-js/stdlib/commit/db56bf5c72c9856b21e27bffefb491a5ab386027) - add C implementation for `stats/base/dists/weibull/variance` [(#4067)](https://github.com/stdlib-js/stdlib/pull/4067)
-   [`aab376a`](https://github.com/stdlib-js/stdlib/commit/aab376a914ab10e12c96d747034d1f989bf95125) - added C implementation for `stats/base/dists/weibull/mode` [(#4324)](https://github.com/stdlib-js/stdlib/pull/4324)
-   [`4e93083`](https://github.com/stdlib-js/stdlib/commit/4e930835186289973b9bf3600a9a66bfddef1ae3) - add C implementation of `stats/base/dists/weibull/logpdf`
-   [`1a68a1f`](https://github.com/stdlib-js/stdlib/commit/1a68a1fde228b54088fa648aedb33f81d2e27c30) - add C implementation of `stats/base/dists/weibull/pdf`
-   [`b05f89e`](https://github.com/stdlib-js/stdlib/commit/b05f89e216ef3c44391349a1402f51ac39855a6e) - add C implementation of `stats/base/dists/weibull/median`
-   [`f9f468e`](https://github.com/stdlib-js/stdlib/commit/f9f468e240d7e5b5d155279e4386b8b606cd8227) - add C implementation of `stats/base/dists/weibull/cdf`
-   [`23b4953`](https://github.com/stdlib-js/stdlib/commit/23b49531af0772d072da699ca6aac1c3d58add84) - add C implementation of `stats/base/dists/weibull/logcdf`
-   [`db1d12e`](https://github.com/stdlib-js/stdlib/commit/db1d12e38135bf8e67b497e80e9f352e1bcb25cb) - add C implementation for `stats/base/dists/weibull/mean` [(#4052)](https://github.com/stdlib-js/stdlib/pull/4052)

</section>

<!-- /.features -->

<section class="issues">

### Closed Issues

A total of 10 issues were closed in this release:

[#3839](https://github.com/stdlib-js/stdlib/issues/3839), [#3840](https://github.com/stdlib-js/stdlib/issues/3840), [#3843](https://github.com/stdlib-js/stdlib/issues/3843), [#3845](https://github.com/stdlib-js/stdlib/issues/3845), [#3846](https://github.com/stdlib-js/stdlib/issues/3846), [#3848](https://github.com/stdlib-js/stdlib/issues/3848), [#3849](https://github.com/stdlib-js/stdlib/issues/3849), [#3850](https://github.com/stdlib-js/stdlib/issues/3850), [#3851](https://github.com/stdlib-js/stdlib/issues/3851), [#4992](https://github.com/stdlib-js/stdlib/issues/4992)

</section>

<!-- /.issues -->

<section class="commits">

### Commits

<details>

-   [`edccce1`](https://github.com/stdlib-js/stdlib/commit/edccce1444f24145380aa51e8439f95928bda403) - **docs:** replace manual `for` loop in examples [(#9479)](https://github.com/stdlib-js/stdlib/pull/9479) _(by Harsh Yadav)_
-   [`47088cc`](https://github.com/stdlib-js/stdlib/commit/47088cc299d84289a904dd2e7d2cdf0aee9057aa) - **docs:** fix TSDoc comments example code and return annotation values _(by Philipp Burckhardt)_
-   [`2cabe18`](https://github.com/stdlib-js/stdlib/commit/2cabe1887e6a502a306b70580fb5d038da0917f3) - **docs:** fix return values in TSDoc return annotation comments _(by Philipp Burckhardt)_
-   [`5bee874`](https://github.com/stdlib-js/stdlib/commit/5bee874ee2684a62bee21bcb73fbcdf3ab99b159) - **test:** add tests to achieve full coverage _(by Philipp Burckhardt)_
-   [`e2efe32`](https://github.com/stdlib-js/stdlib/commit/e2efe32914d0d9dae5da34e6f7e7bf7655430710) - **chore:** rename exported variable in d.ts file to match name used in example code _(by Philipp Burckhardt)_
-   [`4589cee`](https://github.com/stdlib-js/stdlib/commit/4589cee4e69b2a4c4a433321f413824a69eebb6e) - **docs:** fix return annotation values _(by Philipp Burckhardt)_
-   [`7add020`](https://github.com/stdlib-js/stdlib/commit/7add0201c13e56a0381926ccfd4073c84eaf2ed4) - **test:** use standardized assertion messages and fix lint errors _(by Philipp Burckhardt)_
-   [`fc438e0`](https://github.com/stdlib-js/stdlib/commit/fc438e0edbad0689d6923d6f3edb959b96597662) - **test:** use standardized assertion messages and fix lint errors _(by Philipp Burckhardt)_
-   [`11581aa`](https://github.com/stdlib-js/stdlib/commit/11581aaca8c3cb824cbb92c0c0f80e76890bdb20) - **test:** use standardized assertion messages and fix lint errors _(by Philipp Burckhardt)_
-   [`07f7c05`](https://github.com/stdlib-js/stdlib/commit/07f7c0522c73e6ad9505e1d45035ae439344200d) - **test:** use standardized assertion messages and fix lint errors _(by Philipp Burckhardt)_
-   [`9c21fd2`](https://github.com/stdlib-js/stdlib/commit/9c21fd20ef8b8a6a88abb96d80ea6d8e4c5434eb) - **test:** use .strictEqual() instead of .equal() _(by Philipp Burckhardt)_
-   [`7e24b8b`](https://github.com/stdlib-js/stdlib/commit/7e24b8ba0fff87a56584bb1a2fa106eb88267596) - **test:** slightly increase tolerances for passing tests _(by Philipp Burckhardt)_
-   [`58ce62b`](https://github.com/stdlib-js/stdlib/commit/58ce62b213c03bb13d4effe9a970327d5588bf67) - **docs:** update `stats/base/dists/weibull` examples to use Greek symbols _(by Philipp Burckhardt)_
-   [`5d83a20`](https://github.com/stdlib-js/stdlib/commit/5d83a20bab1fd787ba28f19cb13c20d395398b43) - **style:** remove double empty lines in C files _(by Philipp Burckhardt)_
-   [`ff1dbe2`](https://github.com/stdlib-js/stdlib/commit/ff1dbe2dc6fcdbfd83b50f31655adbdbc1cc7681) - **feat:** add C implementation for `stats/base/dists/weibull/quantile` [(#4233)](https://github.com/stdlib-js/stdlib/pull/4233) _(by Aadish Jain, Philipp Burckhardt, stdlib-bot)_
-   [`56acda8`](https://github.com/stdlib-js/stdlib/commit/56acda846178ab2d33c4ffd73f082d5066873723) - **feat:** add C implementation for stats/base/dists/weibull/skewness [(#4053)](https://github.com/stdlib-js/stdlib/pull/4053) _(by Gururaj Gurram, Philipp Burckhardt, stdlib-bot)_
-   [`3fea614`](https://github.com/stdlib-js/stdlib/commit/3fea61418de659faf20b732fafbbbda7c44dd950) - **feat:** add C implementation for `stats/base/dists/weibull/stdev` [(#4113)](https://github.com/stdlib-js/stdlib/pull/4113) _(by Gururaj Gurram, Philipp Burckhardt, stdlib-bot)_
-   [`3cde5b5`](https://github.com/stdlib-js/stdlib/commit/3cde5b5f79b66613517870b6afedbeda6f93e0bc) - **feat:** add C implementation for `stats/base/dists/weibull/mgf` [(#4321)](https://github.com/stdlib-js/stdlib/pull/4321) _(by Dhruv Arvind Singh, Philipp Burckhardt, stdlib-bot)_
-   [`a7e25d0`](https://github.com/stdlib-js/stdlib/commit/a7e25d09f492c669abb1665c73d9e906c8c22f85) - **chore:** clean-up and fix test tolerances _(by Athan Reines)_
-   [`8f6a179`](https://github.com/stdlib-js/stdlib/commit/8f6a17907838144542105b5d3958d7deda2b2998) - **chore:** clean-up and fix test tolerances _(by Athan Reines)_
-   [`1a50928`](https://github.com/stdlib-js/stdlib/commit/1a50928bcd6fc817278f120fa42686669bbf894f) - **chore:** clean-up _(by Athan Reines)_
-   [`1905832`](https://github.com/stdlib-js/stdlib/commit/19058322e8051dc8352ee03df2bba05c07969aa2) - **feat:** add C implementation for `stats/base/dists/weibull/kurtosis` [(#4068)](https://github.com/stdlib-js/stdlib/pull/4068) _(by Gururaj Gurram, Philipp Burckhardt, stdlib-bot)_
-   [`30e8533`](https://github.com/stdlib-js/stdlib/commit/30e8533310749ffda95559be84bb9155288a96fd) - **feat:** add C implementation for `stats/base/dists/weibull/entropy` [(#4109)](https://github.com/stdlib-js/stdlib/pull/4109) _(by Gururaj Gurram, Philipp Burckhardt, stdlib-bot)_
-   [`db56bf5`](https://github.com/stdlib-js/stdlib/commit/db56bf5c72c9856b21e27bffefb491a5ab386027) - **feat:** add C implementation for `stats/base/dists/weibull/variance` [(#4067)](https://github.com/stdlib-js/stdlib/pull/4067) _(by Gururaj Gurram, Philipp Burckhardt, stdlib-bot)_
-   [`8f7ce32`](https://github.com/stdlib-js/stdlib/commit/8f7ce3212535ee00b668ec69fdf8f94276104855) - **chore:** clean-up _(by Athan Reines)_
-   [`aab376a`](https://github.com/stdlib-js/stdlib/commit/aab376a914ab10e12c96d747034d1f989bf95125) - **feat:** added C implementation for `stats/base/dists/weibull/mode` [(#4324)](https://github.com/stdlib-js/stdlib/pull/4324) _(by Dhruv Arvind Singh, Philipp Burckhardt, stdlib-bot)_
-   [`a1e230f`](https://github.com/stdlib-js/stdlib/commit/a1e230f29297caa89880e9c194c615a0400fb7bc) - **chore:** clean up cppcheck-suppress comments _(by Karan Anand)_
-   [`1ebcfd6`](https://github.com/stdlib-js/stdlib/commit/1ebcfd618beaf055a7097c89f3794d507fd14947) - **bench:** refactor random number generation in `stats/base/dists/weibull` [(#5342)](https://github.com/stdlib-js/stdlib/pull/5342) _(by Gaurav Jadhav)_
-   [`e61b1de`](https://github.com/stdlib-js/stdlib/commit/e61b1dee3334bacf30d213de5b5f1c7868c0753b) - **docs:** clean-up of C docstrings _(by Philipp Burckhardt)_
-   [`f505ed5`](https://github.com/stdlib-js/stdlib/commit/f505ed56b0c0cc20458f9e51760d45d5abd60b36) - **docs:** clean-up of C docstrings _(by Philipp Burckhardt)_
-   [`58e26cb`](https://github.com/stdlib-js/stdlib/commit/58e26cbf1882734b423124a001180661a6c377bb) - **chore:** fix parameter names, return annotations, and example code _(by Philipp Burckhardt)_
-   [`cac36dd`](https://github.com/stdlib-js/stdlib/commit/cac36ddc0f1b70fa1375259a09e80e3e25af2d60) - **test:** fix variable name _(by Athan Reines)_
-   [`f75a0ce`](https://github.com/stdlib-js/stdlib/commit/f75a0cef6a3112b166dba04c13bada9763cec350) - **chore:** use excess kurtosis consistently _(by Philipp Burckhardt)_
-   [`1fe6f65`](https://github.com/stdlib-js/stdlib/commit/1fe6f651831f7c0090ec6fc6b99707be0f7e6bce) - **test:** fix name of checked variable _(by Philipp Burckhardt)_
-   [`c4ef550`](https://github.com/stdlib-js/stdlib/commit/c4ef5500174a0d77a90b1a72be560938ac56d58d) - **chore:** minor clean-up _(by Philipp Burckhardt)_
-   [`8ada47e`](https://github.com/stdlib-js/stdlib/commit/8ada47eedd19ea9f21a8edc342ee3583e92ac857) - **chore:** fix indentation _(by Philipp Burckhardt)_
-   [`33a4af8`](https://github.com/stdlib-js/stdlib/commit/33a4af8ea02d79120618cb4d50edb87d8aeab6a0) - **chore:** remove extra spaces _(by Philipp Burckhardt)_
-   [`1d5aa47`](https://github.com/stdlib-js/stdlib/commit/1d5aa47204c258b674d3db4aec92fbd2475e5ea7) - **chore:** directly draw from the desired distribution instead of adding constants _(by Philipp Burckhardt)_
-   [`97c434d`](https://github.com/stdlib-js/stdlib/commit/97c434de1ac819d4f616202b10ebdce3970a76d8) - **chore:** directly draw from the desired distribution instead of adding constants _(by Philipp Burckhardt)_
-   [`746eae4`](https://github.com/stdlib-js/stdlib/commit/746eae4688b31749105a872b58aaa5e7fb017ae0) - **docs:** fix argument order _(by Athan Reines)_
-   [`0d52a8a`](https://github.com/stdlib-js/stdlib/commit/0d52a8a0eec7221c0147185c4ce3317db0458498) - **chore:** minor clean-up _(by Philipp Burckhardt)_
-   [`d88905f`](https://github.com/stdlib-js/stdlib/commit/d88905fbd9006bf223db7ce4959b46f02cf7d73e) - **docs:** fix parameter descriptions in Weibull distribution packages _(by Philipp Burckhardt)_
-   [`b87254d`](https://github.com/stdlib-js/stdlib/commit/b87254d4535a3b90bf3d0068750ed6e9ca5dbc85) - **docs:** fix parameter descriptions in Weibull distribution packages _(by Philipp Burckhardt)_
-   [`4e93083`](https://github.com/stdlib-js/stdlib/commit/4e930835186289973b9bf3600a9a66bfddef1ae3) - **feat:** add C implementation of `stats/base/dists/weibull/logpdf` _(by Vinit Pandit, Philipp Burckhardt)_
-   [`1a68a1f`](https://github.com/stdlib-js/stdlib/commit/1a68a1fde228b54088fa648aedb33f81d2e27c30) - **feat:** add C implementation of `stats/base/dists/weibull/pdf` _(by Vinit Pandit, Philipp Burckhardt)_
-   [`b05f89e`](https://github.com/stdlib-js/stdlib/commit/b05f89e216ef3c44391349a1402f51ac39855a6e) - **feat:** add C implementation of `stats/base/dists/weibull/median` _(by Vinit Pandit, Philipp Burckhardt)_
-   [`f9f468e`](https://github.com/stdlib-js/stdlib/commit/f9f468e240d7e5b5d155279e4386b8b606cd8227) - **feat:** add C implementation of `stats/base/dists/weibull/cdf` _(by Vinit Pandit, Philipp Burckhardt)_
-   [`23b4953`](https://github.com/stdlib-js/stdlib/commit/23b49531af0772d072da699ca6aac1c3d58add84) - **feat:** add C implementation of `stats/base/dists/weibull/logcdf` _(by Vinit Pandit, Philipp Burckhardt)_
-   [`2712c2c`](https://github.com/stdlib-js/stdlib/commit/2712c2c49e251f7dc53e1a984b233c37a2fdb871) - **bench:** only conditionally run benchmarks _(by Philipp Burckhardt)_
-   [`a72a67a`](https://github.com/stdlib-js/stdlib/commit/a72a67a667bcf694e5f8f2bc3c8e62714e5832bc) - **chore:** minor clean-up _(by Philipp Burckhardt)_
-   [`db1d12e`](https://github.com/stdlib-js/stdlib/commit/db1d12e38135bf8e67b497e80e9f352e1bcb25cb) - **feat:** add C implementation for `stats/base/dists/weibull/mean` [(#4052)](https://github.com/stdlib-js/stdlib/pull/4052) _(by Divyansh Seth, Philipp Burckhardt)_
-   [`31fd427`](https://github.com/stdlib-js/stdlib/commit/31fd42744ec5d7073041f97c6f72350b8005c0fc) - **style:** remove unwanted empty lines _(by Philipp Burckhardt)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 10 people contributed to this release. Thank you to the following contributors:

-   Aadish Jain
-   Athan Reines
-   Dhruv Arvind Singh
-   Divyansh Seth
-   Gaurav Jadhav
-   Gururaj Gurram
-   Harsh Yadav
-   Karan Anand
-   Philipp Burckhardt
-   Vinit Pandit

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.2.2">

## 0.2.2 (2024-07-28)

<section class="commits">

### Commits

<details>

-   [`659f752`](https://github.com/stdlib-js/stdlib/commit/659f752db18317bf5fc237fdbcad0d74b61e1ed9) - **style:** add missing spaces _(by Philipp Burckhardt)_
-   [`41d41e9`](https://github.com/stdlib-js/stdlib/commit/41d41e959b4eaad3c631e6898e3144a4015a5458) - **test:** include trailing newlines in Julia-generated JSON fixtures _(by Philipp Burckhardt)_
-   [`9ed7d0e`](https://github.com/stdlib-js/stdlib/commit/9ed7d0e7d57edb5ad0dfb65c944bed87d475cbf3) - **chore:** add missing trailing newlines _(by Philipp Burckhardt)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 1 person contributed to this release. Thank you to this contributor:

-   Philipp Burckhardt

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.2.1">

## 0.2.1 (2024-02-24)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.2.0">

## 0.2.0 (2024-02-14)

<section class="commits">

### Commits

<details>

-   [`9502ed2`](https://github.com/stdlib-js/stdlib/commit/9502ed27e2853e312c556a48bdd7775095e66709) - **build:** replace tslint directive with eslint equivalent _(by Philipp Burckhardt)_
-   [`d73bbf4`](https://github.com/stdlib-js/stdlib/commit/d73bbf43d222f935085f8ecf7526e5f57835f74e) - **build:** replace lint directives _(by Philipp Burckhardt)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 1 person contributed to this release. Thank you to this contributor:

-   Philipp Burckhardt

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.1.0">

## 0.1.0 (2023-09-24)

<section class="features">

### Features

-   [`81ca3ab`](https://github.com/stdlib-js/stdlib/commit/81ca3ab33585150e98a402b3e6d57beb1ec36864) - update minimum TypeScript version

</section>

<!-- /.features -->

<section class="breaking-changes">

### BREAKING CHANGES

-   [`81ca3ab`](https://github.com/stdlib-js/stdlib/commit/81ca3ab33585150e98a402b3e6d57beb1ec36864): update minimum TypeScript version to 4.1

    -   To migrate, users should upgrade their TypeScript version to at least version 4.1.

</section>

<!-- /.breaking-changes -->

<section class="commits">

### Commits

<details>

-   [`81ca3ab`](https://github.com/stdlib-js/stdlib/commit/81ca3ab33585150e98a402b3e6d57beb1ec36864) - **feat:** update minimum TypeScript version _(by Philipp Burckhardt)_
-   [`d5fa8e8`](https://github.com/stdlib-js/stdlib/commit/d5fa8e8a6267a837a25a7027e9fe3e847bc2d1c5) - **test:** use strictEqual checks _(by Philipp Burckhardt)_
-   [`ce7e336`](https://github.com/stdlib-js/stdlib/commit/ce7e3367c0f9477773fe76dd0eca64dc6ad33c02) - **docs:** update equations _(by Philipp Burckhardt)_
-   [`37f032d`](https://github.com/stdlib-js/stdlib/commit/37f032d4a571f667ea99f6f52f60b5d736c627f3) - **docs:** render equations via math code blocks _(by Philipp Burckhardt)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 1 person contributed to this release. Thank you to this contributor:

-   Philipp Burckhardt

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.0.7">

## 0.0.7 (2022-07-08)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.6">

## 0.0.6 (2022-02-16)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.5">

## 0.0.5 (2021-08-22)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.4">

## 0.0.4 (2021-07-07)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.3">

## 0.0.3 (2021-06-27)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.2">

## 0.0.2 (2021-06-16)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.1">

## 0.0.1 (2021-06-15)

No changes reported for this release.

</section>

<!-- /.release -->

