#### When I write a blog website use python + flask, I used jQuery + AJAX many times. Write this wiki to summary of learning results

### Technology stack:
+ Flask 0.11
+ Flask-SQLAlchemy 2.2
+ Flask-WTF 0.12

### Example one
Form Select and AreaText linkage(data from mysql), when change the Select value, AreaText will change the data auto
##### server side
```
@workpad.route("/gettype/<int:type_id>")
def gettype(type_id):
	type = Type.query.get(type_id)
	if type is not None:
		data=type.description
	else:
		data=""
        return return jsonify(success=True, data=data)

@workpad.route('/test')
def test():
	form = testForm()
	form.post_type.choices = [(type.id, type.name) for type in Type.query.all()]
	form.post_type.choices.insert(0, (-1, u'请选择工单类型'))
	form.post_type.default = -1
	return render_template("test.html", form=form)
```

##### form model
```
class testForm(Form):
	text = TextAreaField("text", validators=[DataRequired()])
	post_type = SelectField(coerce=int)
```

##### html code
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>test</title>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width,, initial-scale=1">
    <link rel="stylesheet" href="{{ url_for('static', filename='css/bootstrap.min.css') }}">
    <link rel="stylesheet" href="{{ url_for('static', filename='css/bootstrap-datetimepicker.min.css') }}">
</head>
<body>


<div class="container">
    <form class="form-horizontal" role="form" method="POST" action="">
    {{ form.hidden_tag() }}
    <div class="form-group">
        <label class="col-xs-2 col-sm-2 control-label">类别：</label>
        <div class="col-xs-3 col-sm-3">
            {{form.post_type(class_="form-control", onchange="getType(this.value)")}}
        </div>
    </div>

    <div class="form-group">
        <label class="col-xs-2 col-sm-2 control-label">内容：</label>
        <div class="col-xs-8 col-sm-8">
            {{form.text(class_="form-control", id="editor2")}}
        </div>
    </div>

    <div class="form-group">
        <label class="col-xs-2 col-sm-2 control-label"></label>
        <div class="col-xs-8 col-sm-8">
            <button type="submit" class="btn btn-primary">提交</button>
        </div>

    </div>

</form>
</div>



<script src="https://cdn.bootcss.com/jquery/3.2.1/jquery.min.js"></script>
<script src="{{ url_for('static', filename='js/bootstrap.min.js') }}"></script>
<script src="{{ url_for('static', filename='ckeditor/ckeditor.js') }}"></script>
<script>
    CKEDITOR.replace('editor2');
</script>

<script>
function getType(id) {
        if(id && id != -1)
        {
            var url = "/gettype/"+id;
            $.ajax({
                url: url,
                method: 'GET',
                success:function(data) {
                    CKEDITOR.instances.editor2.setData(data.data);
                }
            });
        }
    }
</script>
</body>
</html>
```

##### Result
![](https://github.com/digyou/jquery-ajax/blob/master/1.png?raw=true)