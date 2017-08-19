#### html code

```
<div class="container-fluid">
    <div class="row" id="lists-result">
        <div class="col-sm-12">
            <table class="table table-bordered table-striped" id="lists_table">
                <thead>
                    <tr>
                        <th>标题</th>
                        <th style="width:10%">类型</th>
                        <th>状态</th>
                        <th>申请时间</th>
                        <th>完成时间</th>
                        <th>申请人</th>
                        <th>运维人员</th>
                        <th>操作</th>
                    </tr>
                </thead>
                <tbody id="tbody">
                </tbody>
            </table>
        </div>
    </div>

    <div class="row">
        <div class="col-md-4" style="font-size: 14px;height:70px;line-height:70px">
            共
            <label style="color: #20A8D8; font-size: 14px;" id="total_query">0</label>
            条记录
        </div>
        <div class="pull-right" style="padding-right:15px;height:70px;line-height:70px">
            <ul id="page" style="padding-top:0px"></ul>
        </div>
    </div>
</div>
```

#### javascript code
```
<script type="text/javascript">
$.ajax({
    url: "{{url_for('workpad.search')}}",
    data: {
        title: $("#title").val(),
        username: $("#username").val(),
        ops_username: $("#ops_username").val(),
        post_type: $("#post_type").val(),
        status: $("#status").val(),
        search_publish_time: $("#search_publish_time").val(),
        search_end_time: $("#search_end_time").val(),
        page_number: 1
    },
    type: "POST",
    dataType: "json",
    success: function(result) {
        var trHTML = '';
        $("tr:has(td)").remove();

        $.each(result.result, function(i, item) {
            trHTML += '<tr><td>' + item.title + '</td><td>' + item.post_type + '</td><td>' + item.status + '</td><td>' + item.publish_time + '</td><td>' + item.end_time + '</td><td>' + item.username + '</td><td>' + item.ops_username + '</td><td><a class="btn btn-default btn-xs" href="http://127.0.0.1:7890/detail/' + item.id + '" role="button">详情</a></td></tr>';
        });
        $('#lists_table').append(trHTML);

        //记录总数
        totalquery = result['totalquery'];
        $('#total_query').html(totalquery);

        //总页数
        totalpage = result['totalpage'];
        $('#total_page').html(totalpage);

        //当前页数
        currentpage = result['page_number'];
        $('#current_page').html(currentpage);

        var options = {
            bootstrapMajorVersion: 3,
            useBootstrapTooltip: false,
            currentPage: currentpage,
            totalPages: totalpage,
            numbersOfPages: 5,
            itemTexts: function(type, page, current) {
                switch(type) {
                    case "first":
                        return "首页";
                    case "prev":
                        return "上一页";
                    case "next":
                        return "下一页";
                    case "last":
                        return "末页";
                    case "page":
                        return page;
                }
            },
            onPageClicked: function(e, originalEvent, type, page) {
                $.ajax({
                    url: "{{url_for('workpad.search')}}",
                    type: "Post",
                    data: {
                        title: $("#title").val(),
                        username: $("#username").val(),
                        ops_username: $("#ops_username").val(),
                        post_type: $("#post_type").val(),
                        status: $("#status").val(),
                        search_publish_time: $("#search_publish_time").val(),
                        search_end_time: $("#search_end_time").val(),
                        page_number: page
                    },
                    success: function(result) {
                        var trHTML = '';
                        $("tr:has(td)").remove();

                        $.each(result.result, function(i, item) {
                            trHTML += '<tr><td>' + item.title + '</td><td>' + item.post_type + '</td><td>' + item.status + '</td><td>' + item.publish_time + '</td><td>' + item.end_time + '</td><td>' + item.username + '</td><td>' + item.ops_username + '</td><td><a class="btn btn-default btn-xs" href="http://127.0.0.1:7890/detail/' + item.id + '" role="button">详情</a></td></tr>';
                        });
                        $('#lists_table').append(trHTML);
                    }
                });
            }
        }
        $("#page").bootstrapPaginator(options);
    }

});
```

#### server api
```
@workpad.route("/search", methods=["POST"])
@login_required
def search():
	posts = Post.query.filter(*filters).order_by(Post.publish_time.desc())\
		.paginate(int(request.form.get("page_number")), 20)

	result = []
	for post in posts.items:
		if post.ops_id:
			ops_username = post.ops.alias
		else:
			ops_username = ""

		result.append({"title": post.title,
		               "post_type": post.type.name,
		               "status": post.status.name,
		               "publish_time": post.publish_time.strftime("%Y-%m-%d %H:%M:%S"),
		               "end_time": post.end_time.strftime("%Y-%m-%d %H:%M:%S"),
		               "username": post.user.alias,
		               "ops_username": ops_username,
		               "id": post.id})

	return jsonify(result=result,
	               totalpage=posts.pages,
	               totalquery=posts.total,
	               page_number=posts.page)
```

#### result
![](https://github.com/digyou/jquery-ajax/blob/master/2.png?raw=true)