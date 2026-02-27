# AGENTS.md

## Cursor Cloud specific instructions

This is a minimal static HTML repository ("My-First-Repo") with no build tools, package managers, or dependencies.

### Repository structure
- `README.md` — Project description
- `2nd Draft` — Static HTML page ("My Vehicle Gallery") with no file extension

### Running the application
The HTML file `2nd Draft` has no `.html` extension, so a standard `python3 -m http.server` will serve it with the wrong MIME type (`application/octet-stream`), causing browsers to download it instead of rendering it. Use the custom server script at `/tmp/serve.py` or serve with a tool that allows setting the content type explicitly:

```bash
python3 -c "
import http.server, socketserver, os

class HTMLHandler(http.server.SimpleHTTPRequestHandler):
    def do_GET(self):
        path = self.translate_path(self.path)
        if os.path.isfile(path) and '.' not in os.path.basename(path):
            with open(path, 'rb') as f:
                content = f.read()
            self.send_response(200)
            self.send_header('Content-Type', 'text/html; charset=utf-8')
            self.send_header('Content-Length', str(len(content)))
            self.end_headers()
            self.wfile.write(content)
        else:
            super().do_GET()

socketserver.TCPServer.allow_reuse_address = True
os.chdir('/workspace')
with socketserver.TCPServer(('', 8080), HTMLHandler) as httpd:
    httpd.serve_forever()
" &
```

Then open `http://localhost:8080/2nd%20Draft` in Chrome.

### Notes
- No lint, test, or build commands exist — the repo has no tooling.
- The HTML page references `style.css` and `assets/` (images/videos) that are not present in the repo. Broken images and unstyled rendering is expected.
