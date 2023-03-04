syntax: 

```vbs
object.jsString ' [string]
```

jsString property returns JSON string.

Samples

```asp
<%
Dim o
Set o = jsArray()
o(Null) = 0
o(Null) = 2
o(Null) = 4
o(Null) = 6
o(Null) = 8
Response.Write "this is JSON: " & o.jsString
%>
```

output

```
this is JSON: [0,2,4,6,8]
```