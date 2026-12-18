# openai 3.73.0

## [3.73.0](https://github.com/openai/openai-python/compare/v3.72.0...v3.73.0) (2026-12-18)


### Features

* **api:** support audio in Responses tool results ([#4461](https://github.com/openai/openai-python/issues/4461)) ([563d025](https://github.com/openai/openai-python/commit/563d025d4042686d7bde53a8360a40bc891c2d51))


### Bug Fixes

* check that an upload can be replayed before retrying a 401 ([#4441](https://github.com/openai/openai-python/issues/4441)) ([cd844ea](https://github.com/openai/openai-python/commit/cd844ea3b1b1334aa7003d5367dbe5d39fe99fcb))
* close paused async stream readers before returning ([#4439](https://github.com/openai/openai-python/issues/4439)) ([b5636ce](https://github.com/openai/openai-python/commit/b5636cedadbc48752046d9407b4d24e35c77f6cf))
* **examples:** defer Flex retries when a server delay overflows ([#4448](https://github.com/openai/openai-python/issues/4448)) ([ca08785](https://github.com/openai/openai-python/commit/ca0878536aa71f5253723c301e495fac7b99b30d))
* **examples:** flag malformed image URLs and point to the schema root ([#4452](https://github.com/openai/openai-python/issues/4452)) ([8ddbe48](https://github.com/openai/openai-python/commit/8ddbe48997da1719780deb1adf6272af44c217c9))
* **examples:** let another key use spare tokens in the embedding queue ([#4456](https://github.com/openai/openai-python/issues/4456)) ([502e553](https://github.com/openai/openai-python/commit/502e55384c68fa689aeb36dd76a9e89e1649f5ae))
* **examples:** report when a stateless follow-up loses reasoning ([#4450](https://github.com/openai/openai-python/issues/4450)) ([1dbb356](https://github.com/openai/openai-python/commit/1dbb35671be0d14db92653fd92b99014cc55e338))
* **examples:** run ready embedding jobs while other pools wait ([#4447](https://github.com/openai/openai-python/issues/4447)) ([c0944bb](https://github.com/openai/openai-python/commit/c0944bb84dffd7ab5a31a26d39e65b72121941f2))
* **examples:** suggest a compatible Chat effort for function tools ([#4458](https://github.com/openai/openai-python/issues/4458)) ([94ba827](https://github.com/openai/openai-python/commit/94ba827edb3950fb8942f70df631528318d0a8d5))
* **examples:** verify completion before using a streamed answer ([#4453](https://github.com/openai/openai-python/issues/4453)) ([d487596](https://github.com/openai/openai-python/commit/d487596aada41b5f1298bc7fe1d5d8915285d80d))
* honor retry headers when a buffered response ends early ([#4440](https://github.com/openai/openai-python/issues/4440)) ([c7bee3a](https://github.com/openai/openai-python/commit/c7bee3abf76347e1691189e7f5d3cd7e07af8bba))
* honor Retry-After when retry-after-ms is negative ([#4438](https://github.com/openai/openai-python/issues/4438)) ([cdbf8a6](https://github.com/openai/openai-python/commit/cdbf8a6c3364e4dd8132b6acbeb0af31256d1ef9))
* report an explicit retry stop before checking the delay limit ([#4437](https://github.com/openai/openai-python/issues/4437)) ([ddc7e3f](https://github.com/openai/openai-python/commit/ddc7e3f28385b6703e1eda24bbe918e1a63f0cb7))
* **retries:** honor Retry-After when the millisecond hint is unusable ([#4454](https://github.com/openai/openai-python/issues/4454)) ([4b0cc97](https://github.com/openai/openai-python/commit/4b0cc978fe52c7ef4a8ab2acf989e2cf6ba05cc0))


### Documentation

* clarify the offline top_p warning for Responses ([#4462](https://github.com/openai/openai-python/issues/4462)) ([05979ac](https://github.com/openai/openai-python/commit/05979ac248d7e9b57eaf5142ebc113d19a77deea))
* **examples:** check model access before starting a job ([#4451](https://github.com/openai/openai-python/issues/4451)) ([9f79b30](https://github.com/openai/openai-python/commit/9f79b303c7add8a943320c9b04c29b7b77256f97))
* show bounded Flex retries and how to resume background responses ([#4436](https://github.com/openai/openai-python/issues/4436)) ([b9a3ef4](https://github.com/openai/openai-python/commit/b9a3ef4ad662e1cb639ae84eac2f8cba55cea38b))
* show how to check job inputs before making API requests ([#4442](https://github.com/openai/openai-python/issues/4442)) ([b397b08](https://github.com/openai/openai-python/commit/b397b08ffd1e24e0d6501c67346b0f51aa547b59))
* show how to preserve job progress after API errors and cancellations ([#4443](https://github.com/openai/openai-python/issues/4443)) ([bdd6042](https://github.com/openai/openai-python/commit/bdd60424621c7effae658cb89b4b2265cec54efa))
* use Files for pagination and retire obsolete helper examples ([#4460](https://github.com/openai/openai-python/issues/4460)) ([a6416a5](https://github.com/openai/openai-python/commit/a6416a5cba17774894a2c63a5863af9fdcf7add0))