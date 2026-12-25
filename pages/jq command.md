id:: 6b2e599d-fba0-4af7-9baf-4b79b437e286

- ## Preface
  - [`jq` Tutorial](https://jqlang.org/tutorial/)
  - The `jq` command is provided by macOS.
  - Fetch a set of JSON objects for this tutorial:
    - `curl -s 'https://api.github.com/repos/jqlang/jq/commits?until=2026-09-02' > commits.json`
- ## Tutorial
  - The first 200 bytes of that file look like this:
    - ```
      ~ % head -c 200 commits.json
      [
        {
          "sha": "9d241e277204b83c4a7ddc7d733e5c72f99ef500",
          "node_id": "C_kwDOAE3WVdoAKDlkMjQxZTI3NzIwNGI4M2M0YTdkZGM3ZDczM2U1YzcyZjk5ZWY1MDA",
          "commit": {
            "author": {
              "name": "%                                                                                                      
      ```
    -
  - Start by asking how many commits is in the `commits.json`:
    - ```
      ~ % jq 'length' commits.json
      30
      ```
  - `.[0]` indexes into an array, `.commit` reads a field of the element it picks out, and `jq` pretty-prints the result:
    - ```
      ~ % jq '.[0].commit' commits.json
      {
        "author": {
          "name": "dependabot[bot]",
          "email": "49699333+dependabot[bot]@users.noreply.github.com",
          "date": "2026-09-01T06:30:46Z"
        },
        "committer": {
          "name": "GitHub",
          "email": "noreply@github.com",
          "date": "2026-09-01T06:30:46Z"
        },
        "message": "build(deps): bump markdown from 3.10.2 to 3.10.3 in /docs (#3622)",
        "tree": {
          "sha": "a35a9454bff26f1b7a94d8401ddef014249b3e2a",
          "url": "https://api.github.com/repos/jqlang/jq/git/trees/a35a9454bff26f1b7a94d8401ddef014249b3e2a"
        },
        "url": "https://api.github.com/repos/jqlang/jq/git/commits/9d241e277204b83c4a7ddc7d733e5c72f99ef500",
        "comment_count": 0,
        "verification": {
          "verified": true,
          "reason": "valid",
          "signature": "-----BEGIN PGP SIGNATURE-----\n\nwsF ...",
          "payload": "tree a35a9454bff26f1b7 ...",
          "verified_at": "2026-09-01T06:30:46Z"
        }
      }
      ```
  -