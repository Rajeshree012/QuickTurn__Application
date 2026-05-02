from flask import Flask

app = Flask(__name__)

queue = ["Customer 1", "Customer 2", "Customer 3"]

@app.route('/')
def home():
    return "<h1>QuickTurn Queue Management</h1><br>" + "<br>".join(queue)

if __name__ == "__main__":
    app.run(debug=True)