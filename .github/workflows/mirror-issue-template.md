# From: ${{ github.event.issue.title }}

This issue was automatically mirrored from **${{ github.repository }}**.

Original issue:  
${{ github.event.issue.html_url }}

Opened by: @${{ github.event.issue.user.login }}

---

## Original Content

${{ github.event.issue.body }}

---

## Labels

${{ join(github.event.issue.labels.*.name, ', ') }}
