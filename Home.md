Welcome to the ADP-Project wiki!  
How to use a variable to display different layouts on the same file

`
# TestApp.py file 
from flask import Flask, render_template

app = Flask(__name__, static_url_path='/static')

@app.route('/')
def home():
    login = False # <== variable to be used
    return render_template('Test.html', login = login) # <== remember to assign it in here as well

if __name__ == '__main__':
    app.run()

# Test.html file
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>
{% if login == True %}
<p>hello User</p>
{% endif %}
{% if login == False %}
<p>hello world</p>
{% endif %}
</body>
</html>
`