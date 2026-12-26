# -talo-ai-signal
import os
from flask import Flask, send_from_directory, jsonify

app = Flask(__name__)

@app.route("/")
def home():
    return send_from_directory("static", "index.html")

@app.route("/health")
def health():
    return jsonify({
        "status": "online",
        "app": "TALO AI SIGNAL",
        "version": "1.0"
    })

if __name__ == "__main__":
    port = int(os.environ.get("PORT", 10000))
    app.run(host="0.0.0.0", port=port)
