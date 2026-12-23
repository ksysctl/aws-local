# aws-local

Local AWS for any project. No AWS account, Docker or root needed.

| Service      | URL                    | Data                      |
|--------------|------------------------|---------------------------|
| StackPort UI | http://127.0.0.1:8080  | settings in `data/`       |
| MiniStack    | http://127.0.0.1:4566  | kept in `data/`           |
| AWS Emulator | https://127.0.0.1:9297 | in memory, lost on stop   |

## Use

```bash
aws-local start
aws-local status
aws-local stop
```

From any project folder, pick one:

```bash
aws-local run -- npm run dev        # one command
eval "$(aws-local env)"             # the whole shell
aws-local dotenv >> .env.local      # for tools that load an env file
```

These use MiniStack. Add `emulator` for AWS Emulator, for example
`aws-local run emulator -- aws s3 ls`. Its keys and certificate change on every
start; the files are read again by path, so restart your app after restarting it.

`aws-local reset` deletes all MiniStack data.

## Notes

- Real AWS credentials are cleared by `env` and `run`, but not by `dotenv`.
- Neither emulator is a security test: AWS Emulator does not evaluate IAM policies.
- Node Lambdas run with the `node` on your `PATH` when you ran `aws-local start`. After
  changing Node versions, run `aws-local stop` and `aws-local start`.
- Services do not start at login. Run `aws-local start` after a reboot.

## Reinstall

```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
```

AWS Emulator is unpacked in `~/.local/opt/aws-emulator` from AWS's signed `.deb`.
AWS CLI v2 is in `~/.local/aws-cli`. `~/.local/bin/aws-local` links to `bin/aws-local`.
