To better understand how **Sanctum** is working, there are few key concepts to know about.

### 🗂️ File Stores

A library is composed of one or more **file stores**, each associated with a **store policy**. A store represents data folder within the library. There are three types of file stores:

* **Entity Directory:** Associates each **scoped entity** to its own directory. The structure and contents within each directory are fully determined by the caller.
* **Entity File:** Associates each **scoped entity** to a single file, identified by the entity's name and a fixed file extension. The store **enforces a specific extension** but not the actual content type. Ensuring correctness is the caller's responsibility.
* **Raw:** An unrestricted storage store with no entity association or naming constraints.

Each manager is initialized with two default special storage stores: **isolation** (with **Private policy**) and **tmp** (with **Discard
policy**), not accessible like other stores.

### 🧩 Store Policies

Each file store must be bound to a **store policy**, which governs how it behaves during context isolation and commit operations:

* **Private:** Not accessible from isolated sessions. Only the manager can read or write. Best suited for directories managed by external services.
* **Overwrite:** Accessible via isolated sessions with proper **access scopes**. On commit, any files overlapping **overwritten**. Ideal for general-purpose persistent storage.
* **Full Swap:** Also requires **access scopes** in isolated sessions. On commit, all files are **fully replaced**. Ideal for chunked media where all parts must be replaced atomically.
* **Discard:** Always accessible from isolated sessions with **implicit access** (no scope required). On commit, files in this store are **discarded** — they’re not moved to the main library. The typical use case is a temporary scratch space.

**Raw** stores **cannot** use the **Overwrite** or **Full Swap** policies. Since **raw** has no scoping, overlaps are impossible to resolve reliably.

### 🔒 Isolated Session

All write operations must first go through an **isolated session**. These are temporary, sandboxed environments for staging file operations before committing them to the main library. To create an isolated session, you must request the required **access scopes**.

An **access scope** consists of:

* The **entity-aware storage store** targeted
* The specific **scoped entity** involved

An access scope can only be held by **one session at a time**, preventing conflicts. You can acquire more scopes after context creation if
they are not already claimed. An isolated session can be:

* **Committed:** Changes are applied to the main library, following store policy.
* **Dropped:** All staged changes are discarded.

Once either action is performed, the session is invalidated and can no longer be used.
