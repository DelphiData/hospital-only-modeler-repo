 (cd "$(git rev-parse --show-toplevel)" && git apply --3way <<'EOF' 
diff --git a/hospital-only-modeler-repo/README.md b/hospital-only-modeler-repo/README.md
new file mode 100644
index 0000000000000000000000000000000000000000..5d3744db79f31dbffd30a79a403a0cde1417b7f8
--- /dev/null
+++ b/hospital-only-modeler-repo/README.md
@@ -0,0 +1,19 @@
+# Hospital-Only Workflow Modeler
+
+This folder is a ready-to-push standalone repository containing the hospital-only
+workflow modeler. To publish it to GitHub:
+
+1. Create a new GitHub repository (empty, without README).
+2. Download or copy the contents of this `hospital-only-modeler-repo` folder.
+3. Initialize git inside the folder and push to your new remote:
+   ```bash
+   cd hospital-only-modeler-repo
+   git init
+   git add .
+   git commit -m "Initial commit"
+   git remote add origin <your-new-repo-url>
+   git push -u origin main
+   ```
+
+The UI only references hospital-owned resources and omits Thynk-specific costs
+and navigator outsourcing metrics.
 
EOF
)
