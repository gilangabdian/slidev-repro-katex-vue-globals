---
theme: default
---

# Control (works because of spaces inside `{{ }}`)

Slide {{ $page }} of {{ $nav.total }}

---

# Case 1: `{{$page}}` and `{{$nav.total}}` without spaces (crashes)

Slide {{$page}} of {{$nav.total}}

---

# Case 2: `{{$slidev.*}}` without spaces (crashes)

{{$slidev.nav.currentPage}}/{{$slidev.nav.total}}