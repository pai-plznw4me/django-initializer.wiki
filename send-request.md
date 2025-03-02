## Send request 
``` javascript
        let table = $('#todo_table').DataTable()
        let id = table.cell(this).node().id
        var server_ip = 'http://localhost:8000/todo/inverse_complete'
        let querystring = '?element_id=' + id
        let msg = server_ip + querystring

        var xhr = new XMLHttpRequest();
        xhr.open('GET', msg, false);
        xhr.send();
        let changed_complete = xhr.response
```
