Ye aapke GitHub Wiki repository ka exact link hai:

step-functions-workflows-collection.wiki

rananisarsb51214

Wiki

 Open GitHub Wiki

### Sidebar update

Aapke Wiki repo ka URL:

```bash
https://github.com/rananisarsb51214/step-functions-workflows-collection.wiki.git
```

### Clone Wiki

```bash
git clone https://github.com/rananisarsb51214/step-functions-workflows-collection.wiki.git

cd step-functions-workflows-collection.wiki
```

### Create `_Sidebar.md`

```bash
cat > _Sidebar.md <<'EOF'
# AWS Step Functions

**Navigation**

- [[Home]]
- [[Getting Started]]
- [[Workflow Patterns]]
  - [[Sequential Workflows]]
  - [[Parallel Workflows]]
  - [[Retry & Error Handling]]
  - [[Choice Routing]]
  - [[Map Processing]]
- [[Security & IAM]]
- [[Testing & Troubleshooting]]
- [[Contributing]]
- [[AWS Reference]]

---

**Resources**

- [AWS Step Functions](https://aws.amazon.com/step-functions/)
- [Developer Guide](https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html)
- [Amazon States Language](https://states-language.net/)

---

**Project**

- [Repository](https://github.com/rananisarsb51214/step-functions-workflows-collection)
- [Issues](https://github.com/rananisarsb51214/step-functions-workflows-collection/issues)
- [Pull Requests](https://github.com/rananisarsb51214/step-functions-workflows-collection/pulls)
EOF
```

### Commit & Push

```bash
git add _Sidebar.md
git commit -m "docs: add wiki sidebar navigation"
git push origin master
```

Agar branch `main` hai:

```bash
git push origin main
```

Result: Wiki ke right side par navigation sidebar appear hoga.
