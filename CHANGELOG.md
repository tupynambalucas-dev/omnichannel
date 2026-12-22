# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Features

- **api:** harden webhook rate-limit, SSRF guard, and mark-as-read (@tupynambalucas) ([#21](https://github.com/tupynambalucas-dev/omnichannel/pull/21)) ([f37c389](https://github.com/tupynambalucas-dev/omnichannel/commit/f37c389a8ae3ab2d1e94a06888a35e269dbd4c6a))
- **api:** enforce production webhook HMAC guard and all 5 doc rails (@tupynambalucas) ([0f2cb8f](https://github.com/tupynambalucas-dev/omnichannel/commit/0f2cb8fce718bd027d66b80c96d77dd0bca97f38))
- **workflow:** implement standard WhatsApp conversational onboarding bot (@tupynambalucas) ([#9](https://github.com/tupynambalucas-dev/omnichannel/pull/9)) ([ecdeb6c](https://github.com/tupynambalucas-dev/omnichannel/commit/ecdeb6c9c5e417c559bfd9528b6a17a890ac4ce0))
- **plugins:** configure all agent-mesh plugins in workspace (@tupynambalucas) ([#8](https://github.com/tupynambalucas-dev/omnichannel/pull/8)) ([da6b77e](https://github.com/tupynambalucas-dev/omnichannel/commit/da6b77ecd00322bc094ba4b7345860665c1f0891))
- **workflow:** implement guided conversation prototype (@tupynambalucas) ([#1](https://github.com/tupynambalucas-dev/omnichannel/pull/1)) ([cd9eaee](https://github.com/tupynambalucas-dev/omnichannel/commit/cd9eaee9367bae74c26bfcb73eec354020478849))
- **agents:** consume all plugins via agent-mesh umbrella package (@tupynambalucas) ([#2](https://github.com/tupynambalucas-dev/omnichannel/pull/2)) ([f115805](https://github.com/tupynambalucas-dev/omnichannel/commit/f1158055560b7215cdac9a015e42ad9acb6fc900))
- **init:** bootstrap enterprise multi-tenant omnichannel gateway and fsm engine (@tupynambalucas) ([131b1eb](https://github.com/tupynambalucas-dev/omnichannel/commit/131b1eb2ea4dc407b849ff146132f33d6aae0424))

### Bug Fixes

- **ignore:** remove trailing wildcard from .ignore and .rgignore (@tupynambalucas) ([#13](https://github.com/tupynambalucas-dev/omnichannel/pull/13)) ([ffded47](https://github.com/tupynambalucas-dev/omnichannel/commit/ffded476f71bb37e26afc396d9d4c9ede453096e))

### Documentation

- **readme:** replace legacy husky entry with lefthook.yml (@tupynambalucas) ([#30](https://github.com/tupynambalucas-dev/omnichannel/pull/30)) ([da4e075](https://github.com/tupynambalucas-dev/omnichannel/commit/da4e07578de9850d86d0a6776fec769229fbd6ee))
- **agents:** standardize omnichannel AGENTS.md routers (@tupynambalucas) ([#28](https://github.com/tupynambalucas-dev/omnichannel/pull/28)) ([429327f](https://github.com/tupynambalucas-dev/omnichannel/commit/429327ffa6f929c3519ebe8448b352a903d3bf8d))
- **changelog:** adopt docusaurus isolated link and committers standard (@tupynambalucas) ([#24](https://github.com/tupynambalucas-dev/omnichannel/pull/24)) ([739cabf](https://github.com/tupynambalucas-dev/omnichannel/commit/739cabfe72aba1e85f314ea6444ee1311d1aff4a))
- **changelog:** deploy declarative git-cliff configuration conforming to docusaurus format (@tupynambalucas) ([#23](https://github.com/tupynambalucas-dev/omnichannel/pull/23)) ([85827e4](https://github.com/tupynambalucas-dev/omnichannel/commit/85827e4d3abf1258ff0d0352bf354239f7461df2))
- **changelog:** align with docusaurus pull request link format (@tupynambalucas) ([#20](https://github.com/tupynambalucas-dev/omnichannel/pull/20)) ([6841635](https://github.com/tupynambalucas-dev/omnichannel/commit/68416350db6704cfb5b9f17dedd7ae3b0fa01d31))
- **changelog:** create keep a changelog file (@tupynambalucas) ([#19](https://github.com/tupynambalucas-dev/omnichannel/pull/19)) ([001e07d](https://github.com/tupynambalucas-dev/omnichannel/commit/001e07d8f553c7428f49390165452fea90bc374b))
- **omnichannel:** align context routers, diataxis docs, and strict lint (@tupynambalucas) ([8e493d6](https://github.com/tupynambalucas-dev/omnichannel/commit/8e493d6993db3502ecdcd7aaed9c1fa9d4c55878))
- **agents:** enforce .agents/plans storage and clean ignore triad (@tupynambalucas) ([#11](https://github.com/tupynambalucas-dev/omnichannel/pull/11)) ([fc09116](https://github.com/tupynambalucas-dev/omnichannel/commit/fc09116a65fdc2ad22caf743e3bc542a62feb8b9))
- **readme:** standardize omnichannel monorepo root documentation (@tupynambalucas) ([#10](https://github.com/tupynambalucas-dev/omnichannel/pull/10)) ([23b38ba](https://github.com/tupynambalucas-dev/omnichannel/commit/23b38ba9e4d7d7525fcbb16c9df7e83c889149b9))
- **agents:** document plan dual-storage and register plugins (@tupynambalucas) ([#7](https://github.com/tupynambalucas-dev/omnichannel/pull/7)) ([3b7b771](https://github.com/tupynambalucas-dev/omnichannel/commit/3b7b771508a7ffea7df2b8f3f81c4c6f47cc08a4))
- **agents:** document umbrella package and sovereign launchers (@tupynambalucas) ([#4](https://github.com/tupynambalucas-dev/omnichannel/pull/4)) ([7cc018d](https://github.com/tupynambalucas-dev/omnichannel/commit/7cc018d99cebbeb30438eaf761ac0ebde989f282))

### Code Refactoring

- **hooks:** migrate from husky to lefthook and purge lint-staged (@tupynambalucas) ([#22](https://github.com/tupynambalucas-dev/omnichannel/pull/22)) ([81fdb8f](https://github.com/tupynambalucas-dev/omnichannel/commit/81fdb8f35f90a40813e43bd98f977cacd9a93490))

### New Contributors

- @tupynambalucas made their first contribution in [#30](https://github.com/tupynambalucas-dev/omnichannel/pull/30)

- @dependabot[bot] made their first contribution in [#17](https://github.com/tupynambalucas-dev/omnichannel/pull/17)
