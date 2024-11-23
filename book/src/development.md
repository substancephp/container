## Development

PRs and Issues are welcome. Please accompany any code contributions with appropriate test coverage.

The usual `composer`-based tooling is used, with `phpunit` for tests.

Run `composer list` to see the available development related commands. Besides the standard
`composer` suite, there are various custom commands defined in the `"scripts"` section of
`composer.json`. For example `composer qa` runs various code quality assurance tools.

You will need [phive](https://github.com/phar-io/phive), 
[phpDocumentor](https://docs.phpdoc.org/guide/getting-started/installing.html) and
[mdBook](https://github.com/rust-lang/mdBook) to generate the documentation.
