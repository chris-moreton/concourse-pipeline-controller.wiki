# The Pipeline Controller

This is a single-job Concourse pipeline that manages the pipelines of other services within the same Concourse instance.

It scans specified Git code repositories for updates to pipeline configurations.

When an update is detected, the updated pipeline configuration is applied and the pipeline is triggered.

This allows developers working on the specified Git repositories to manage the pipeline without needing to install anything on their local machines.

It also enforces a consistency of pipeline configuration across projects.

Not in place yet, this controller will also provide common components for pipelines to bring further conistency across projects and to provide out-of-the-box solutions for service developers.
