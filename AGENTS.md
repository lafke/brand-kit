# AGENTS.md

Follow the shared rules in lafke/workspace and the guidance in this repository’s README.

## Development scripts

Use Go and prefer its standard library for new development, build, test, evaluation,
audit and release tools. Keep complex logic in Go. Run gofmt, go vet and go test.
Use POSIX sh for public installers and bootstrap steps before Go is available.
Limit Bash to host-specific operations or features POSIX sh cannot provide.
Keep shell launchers thin. Do not add Python scripts, or Python inside shell scripts and workflows.
Avoid other languages for development tools.
Reserve Rust for the engine, reasoning and Rust-specific verification. Product code,
its tests and runtime-specific probes keep their native language. Document the
reason and scope of any exception. Keep existing release and security checks intact.
