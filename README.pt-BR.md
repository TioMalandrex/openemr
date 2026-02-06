[![Syntax Status](https://github.com/openemr/openemr/actions/workflows/syntax.yml/badge.svg)](https://github.com/openemr/openemr/actions/workflows/syntax.yml)
[![Styling Status](https://github.com/openemr/openemr/actions/workflows/styling.yml/badge.svg)](https://github.com/openemr/openemr/actions/workflows/styling.yml)
[![Testing Status](https://github.com/openemr/openemr/actions/workflows/test.yml/badge.svg)](https://github.com/openemr/openemr/actions/workflows/test.yml)
[![JS Unit Testing Status](https://github.com/openemr/openemr/actions/workflows/js-test.yml/badge.svg)](https://github.com/openemr/openemr/actions/workflows/js-test.yml)
[![PHPStan](https://github.com/openemr/openemr/actions/workflows/phpstan.yml/badge.svg)](https://github.com/openemr/openemr/actions/workflows/phpstan.yml)
[![Rector](https://github.com/openemr/openemr/actions/workflows/rector.yml/badge.svg)](https://github.com/openemr/openemr/actions/workflows/rector.yml)
[![ShellCheck](https://github.com/openemr/openemr/actions/workflows/shellcheck.yml/badge.svg)](https://github.com/openemr/openemr/actions/workflows/shellcheck.yml)
[![Docker Compose Linting](https://github.com/openemr/openemr/actions/workflows/docker-compose-lint.yml/badge.svg)](https://github.com/openemr/openemr/actions/workflows/docker-compose-lint.yml)
[![Dockerfile Linting](https://github.com/openemr/openemr/actions/workflows/hadolint.yml/badge.svg)](https://github.com/openemr/openemr/actions/workflows/hadolint.yml)
[![Isolated Tests](https://github.com/openemr/openemr/actions/workflows/isolated-tests.yml/badge.svg)](https://github.com/openemr/openemr/actions/workflows/isolated-tests.yml)
[![Inferno Certification Test](https://github.com/openemr/openemr/actions/workflows/inferno-test.yml/badge.svg)](https://github.com/openemr/openemr/actions/workflows/inferno-test.yml)
[![Composer Checks](https://github.com/openemr/openemr/actions/workflows/composer.yml/badge.svg)](https://github.com/openemr/openemr/actions/workflows/composer.yml)
[![Composer Require Checker](https://github.com/openemr/openemr/actions/workflows/composer-require-checker.yml/badge.svg)](https://github.com/openemr/openemr/actions/workflows/composer-require-checker.yml)
[![API Docs Freshness Checks](https://github.com/openemr/openemr/actions/workflows/api-docs.yml/badge.svg)](https://github.com/openemr/openemr/actions/workflows/api-docs.yml)
[![codecov](https://codecov.io/gh/openemr/openemr/graph/badge.svg?token=7Eu3U1Ozdq)](https://codecov.io/gh/openemr/openemr)

[![Backers on Open Collective](https://opencollective.com/openemr/backers/badge.svg)](#apoiadores) [![Sponsors on Open Collective](https://opencollective.com/openemr/sponsors/badge.svg)](#patrocinadores)

# OpenEMR

[OpenEMR](https://open-emr.org) é uma aplicação gratuita e de código aberto para registros eletrônicos de saúde e gestão de práticas médicas. Ela oferece recursos totalmente integrados de registros eletrônicos de saúde, gestão de práticas, agendamento, faturamento eletrônico, internacionalização, suporte gratuito, uma comunidade vibrante e muito mais. Funciona em Windows, Linux, Mac OS X e muitas outras plataformas.

### Contribuindo

OpenEMR é líder em software de código aberto para saúde e compreende uma comunidade grande e diversa de desenvolvedores de software, profissionais de saúde e educadores com uma mistura muito saudável de voluntários e profissionais. [Junte-se a nós e aprenda como começar a contribuir hoje!](https://open-emr.org/wiki/index.php/FAQ#How_do_I_begin_to_volunteer_for_the_OpenEMR_project.3F)

> Já está confortável com git? Confira [CONTRIBUTING.md](CONTRIBUTING.md) para instruções rápidas de configuração e requisitos para contribuir com o OpenEMR resolvendo um bug ou adicionando um recurso incrível 😊.

### Suporte

Suporte comunitário e profissional pode ser encontrado [aqui](https://open-emr.org/wiki/index.php/OpenEMR_Support_Guide).

Documentação extensa e fóruns podem ser encontrados no [site do OpenEMR](https://open-emr.org) que podem ajudá-lo a se familiarizar mais com o projeto 📖.

### Relatando Problemas e Bugs

Relate-os no [Issue Tracker](https://github.com/openemr/openemr/issues). Se você não tiver certeza se é um problema/bug, sinta-se sempre à vontade para usar o [Fórum](https://community.open-emr.org/) e o [Chat](https://www.open-emr.org/chat/) para discutir sobre o problema 🪲.

### Relatando Vulnerabilidades de Segurança

Confira [SECURITY.md](.github/SECURITY.md)

### API

Confira [API_README.md](API_README.md)

### Docker

Confira [DOCKER_README.md](DOCKER_README.md)

### FHIR

Confira [FHIR_README.md](FHIR_README.md)

### Para Desenvolvedores

Se estiver usando o OpenEMR diretamente do repositório de código, os seguintes comandos irão construir o OpenEMR (Node.js versão 22.* é necessário):

```shell
composer install --no-dev
npm install
npm run build
composer dump-autoload -o
```

### Contribuidores

Este projeto existe graças a todas as pessoas que contribuíram. [[Contribuir]](CONTRIBUTING.md).
<a href="https://github.com/openemr/openemr/graphs/contributors"><img src="https://opencollective.com/openemr/contributors.svg?width=890" /></a>


### Patrocinadores

Agradecimentos aos nossos [Patrocinadores Principais da Certificação ONC](https://www.open-emr.org/wiki/index.php/OpenEMR_Certification_Stage_III_Meaningful_Use#Major_sponsors)!


### Licença

[GNU GPL](LICENSE)
