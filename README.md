# D365 F&O X++ samples

Small, readable samples for Microsoft Dynamics 365 Finance & Operations development.
Each folder shows one pattern, the reason for it, and the traps.

> These samples are written for study. They are not built against a specific build and they are not tested in a live environment. Test them in a development VM before you use them in any project. They contain no client code, no client names and no client metadata.

## What is here

| Folder | Pattern | Use it when |
| --- | --- | --- |
| [`src/batch`](src/batch) | SysOperation batch: controller, service, contract | You need a batch job with a dialog and parameters |
| [`src/coc`](src/coc) | Chain of Command extension | You must change standard behaviour without copying code |
| [`docs/dmf-entity-checklist.md`](docs/dmf-entity-checklist.md) | Data entity with staging | You import data with DMF |
| [`docs/error-handling.md`](docs/error-handling.md) | Batch error handling | A batch must log bad rows and keep going |

## How to read a sample

1. Open the `.xpp` file first. It has the code and the comments.
2. Read the matching note in `docs/`, if there is one.
3. Copy the shape, not the names. Rename to fit your model.

## A note on style

- Prefix custom objects in a way your team agrees on. The samples use `AR` for "Ahmed Rustam" — change it.
- Keep the `SysOperation` framework: do not put business logic in the controller.
- Never select `*` in a loop. Use `while select` with the fields you need.
- Write errors with `ttsbegin` / `ttscommit` boundaries that match the business step.

## Licence

MIT. See [LICENSE](LICENSE).

## More

The theory behind these patterns is in the [D365 F&O developer handbook](https://github.com/Arckx/dynamics365-fo-developer-handbook).
