# Resources & File Browsing

This page covers the ways files move between you and a session: the agent-driven resource gallery, the git diff viewer, uploading attachments to your own messages, and browsing the filesystem to set a session's working directory.

## Resource Gallery

Agents register resources for you to review via MCP tools exposed as `mcp__resources__register_resource` (and the deprecated alias `register_image`) - implemented in `src/mcp/resource_mcp_tools.py`. This is how an agent shows you a screenshot, a generated report, a log file, or any other file it wants you to see without you having to go dig through the filesystem yourself.

- **Registering**: the agent calls `register_resource(file_path=..., title=..., description=...)` with an absolute path; the backend reads the file directly (max 10MB) and exposes it at `/api/sessions/{session_id}/resources/{resource_id}`.
- **Supported types**: a broad allow-list - text/log/markdown, most source/code files, config formats (JSON/YAML/TOML/etc.), images (PNG/JPG/GIF/WEBP/SVG/BMP/ICO/TIFF), video (WEBM/MP4), and a few data formats (SQL, GraphQL).
- **Versioning**: re-registering a file under the *same filename* as a previous registration creates a new version of that same gallery card rather than a separate entry - the gallery shows the newest version with prior versions in an expandable history. Agents are explicitly instructed not to invent suffixed filenames like `report_v2.md` to fake this - same filename is the actual versioning key.
- **Inline images**: registering an image returns ready-to-use markdown the agent can paste directly into its response so the image also renders inline in the chat, in addition to appearing in the gallery.
- **Discovery tools**: agents can also call `list_resources` (optionally filtered by format/type) and `get_resource` (by ID or filename) to look up what's already been registered - useful for an agent checking its own prior output.

In the UI (`ResourceGallery.vue`, in the session's Task Panel), resources are searchable, filterable by type (image/video/text), sortable (newest/oldest/name), and viewable as a grid or a list. This is entirely separate from message **attachments** (below) - resources are things the *agent* pushes to you; attachments are files *you* push to the agent.

## Diff Viewer

The Diff Panel (`DiffPanel.vue`, Task Panel) shows git changes in the session's working directory, with two modes:

- **Total Changes** - every change since `main` (or the repo's default branch), shown as a file tree with per-file +/- stat counts.
- **By Commit** - the same changes broken out commit-by-commit, including a synthetic "uncommitted" pseudo-commit for anything not yet committed.

A stats bar summarizes total insertions/deletions, file count, and commit count; a refresh button re-pulls the diff on demand. If the working directory isn't a git repo, or there's a backend error resolving the diff (e.g., no remote configured), the panel shows that state directly rather than an empty tree.

## Message attachments (uploads)

Separately from agent-registered resources, you can attach files directly to a message you send - handled by `src/file_upload.py` and rendered via `AttachmentList.vue`/`AttachmentChip.vue` in the composer. Key constraint: uploads are capped at **5MB per file** (smaller than the 10MB cap on agent-registered resources). Uploaded files are stored per-session, get an image preview when applicable (or a type icon otherwise), and show upload progress/errors inline in the composer before you send.

Legion's `send_comm` tool uses a related mechanism when one session sends files to another (copied into the recipient's session, auto-approved for `Read`, same 10MB-per-file cap) - see [[Minion Hierarchies & Communication]] for that flow.

## Browsing the filesystem for a working directory

Setting or changing a session's working directory (at project creation, or later from a session's info modal) uses the same shared **Folder Browser** modal (`FolderBrowserModal.vue`, mounted once globally in `App.vue`, opened via `uiStore.showModal('folder-browser', ...)`). It lets you type or select a directory path, refresh the listing, and navigate the server's filesystem interactively rather than having to know an absolute path up front. It's the same component whether you're picking a directory for a brand-new project or repointing an existing session.

## See also

- [[Tool Call Visualization]] - how the tool calls that produce diffs/resources render inline
- [[Sessions]] - working directory as part of session configuration
- [[Minion Hierarchies & Communication]] - file attachments on inter-session comms
- [[Docker Isolation & Sandboxing]] - how working directory and file access interact with sandboxing
