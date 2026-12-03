
# django-q-sentry

A [Django Q](https://github.com/Koed00/django-q/) Error Reporter plugin adding Sentry support.

Version 0.2.0 requires Python 3.10+ and `sentry-sdk>=3.0.0,<4.0.0`. If you are still on sentry-sdk 2.x, see [Upgrading from sentry-sdk 2.x](#upgrading-from-sentry-sdk-2x) before upgrading.

### Installation

This package is not installed from PyPI. Install it directly from this repository:

```
$ pip install "django-q-sentry @ git+https://github.com/WyzPlan/django-q-sentry.git@master"
```

Or add the same line to `requirements.txt`:

```
django-q-sentry @ git+https://github.com/WyzPlan/django-q-sentry.git@master
```

Or, with [uv](https://docs.astral.sh/uv/):

```
$ uv add "django-q-sentry @ git+https://github.com/WyzPlan/django-q-sentry.git@master"
```

To get reproducible installs, replace `@master` with a tag or commit SHA.

> This plugin requires Django Q version 0.8.1 or greater, or [django-q2](https://github.com/django-q2/django-q2) (tested with 1.11.1). Both register the `sentry` error reporter entry point that loads this plugin, so no extra configuration is needed beyond installing it.

### Usage

Configure Sentry via the Django Q `Q_CLUSTER` dictionary in your Django project's `settings.py`. It is important that the `sentry` key be set in the `error_reporter` dictionary, as this name aligns with the project's entry point for this plugin. The only required configuration entry is your Sentry DSN.
If `sentry_sdk.init()` has already been called in your code, the existing Sentry configuration is used and the options below are ignored.
```python
Q_CLUSTER = {
    'error_reporter': {
        'sentry': {
            'dsn': 'https://******@sentry.io/<project>'
        }
    }
}
```
Please check the [python sentry client configuration docs](https://docs.sentry.io/platforms/python/) for more options. Additional key-value pairs defined in `Q_CLUSTER['error_reporter']['sentry']` are passed directly as kwargs to [`sentry_sdk.init()`](https://docs.sentry.io/platforms/python/configuration/options/).

### Upgrading from sentry-sdk 2.x

#### Removed `init()` options

sentry-sdk 3.0 removed several `init()` options. If any of them are in `Q_CLUSTER['error_reporter']['sentry']`, `sentry_sdk.init()` raises `TypeError: Unknown option '<name>'`. That happens while Django Q loads its config during `django.setup()`, so the whole Django app fails to start (web processes included), not just the cluster. Common ones:

| Removed option | Replacement |
| --- | --- |
| `send_default_pii` | `data_collection` (see the [migration guide](https://github.com/getsentry/sentry-python/blob/master/MIGRATION_GUIDE.md#migrating-from-send_default_pii-to-data_collection)) |
| `include_local_variables` | `data_collection={"stack_frame_variables": ...}` |
| `include_source_context` | `data_collection={"frame_context_lines": ...}` |
| `event_scrubber` | `data_collection`, plus `before_send` for custom scrubbing |
| `enable_tracing` | `traces_sample_rate=1.0` |
| `profiles_sample_rate` / `profiles_sampler` | `profile_session_sample_rate` (continuous profiling) |
| `propagate_traces` | `trace_propagation_targets` |
| `before_send_transaction` | `before_send_span` |
| `enable_logs`, `enable_metrics` | Remove them; logs no longer need to be enabled |

See the full [sentry-sdk 3.0 migration guide](https://github.com/getsentry/sentry-python/blob/master/MIGRATION_GUIDE.md) for the complete list. If you call `sentry_sdk.init()` yourself, the same options need updating there.

#### Stack frame variables are no longer scrubbed

sentry-sdk 2.x filtered local variables with sensitive-looking names (such as `password`) from stack traces by default. sentry-sdk 3.0 removed that default scrubbing, so a task argument like `password="hunter2"` is now sent to Sentry as plain text in the task function's stack frame.

Also note that the Django Q worker frame holds the whole `task` dict, so task `args` and `kwargs` are sent in the stack frame variables on both 2.x and 3.x.

To restore name-based filtering:

```python
Q_CLUSTER = {
    'error_reporter': {
        'sentry': {
            'dsn': 'https://******@sentry.io/<project>',
            'data_collection': {
                'stack_frame_variables': {'mode': 'denylist'},
            },
        }
    }
}
```

You can add your own terms with `{'mode': 'denylist', 'terms': [...]}`.

The denylist only matches top-level variable names, so it filters the task function's own `password` argument but not `task['kwargs']['password']` in the worker frame. If task arguments can contain secrets, stop sending local variables entirely (see the `stack_frame_variables` setting in the [`data_collection` docs](https://docs.sentry.io/platforms/python/configuration/options/)) or strip them in a `before_send` callback.

#### Logging

The sentry-sdk 3.0 logging integration is no longer enabled by default, and no longer creates events from log records by default. This plugin still keeps the `django-q` and `django_q` loggers from creating duplicate Sentry events if you enable it with `event_level` set. Their log lines can still reach Sentry Logs.

### Development

This project is managed with [uv](https://docs.astral.sh/uv/).

```
$ uv sync                     # create .venv and install the package and its dependencies
$ uv build                    # build the sdist and wheel into dist/
$ uv version --bump patch     # bump the version (patch, minor or major) in pyproject.toml
```

The version lives only in `pyproject.toml`; `django_q_sentry.VERSION` reads it from the installed package metadata.
