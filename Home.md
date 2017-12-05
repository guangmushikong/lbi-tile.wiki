TileLayer List    
[Demo](http://54.223.166.139:8080)  

<table>
<tr>
	<td>ID</td>    
	<td>名称</td> 
    <td>URL模板</td>
    <td>协议</td>
    <td>输出格式</td>
    <td>备注</td> 
</tr>
<tr>
	<td>1</td>    
	<td>古交</td> 
    <td>http://54.223.166.139:8080/tile/gujiao/{z}/{x}/{y}</td>
<td>XYZ</td><td>png</td>
    <td> </td> 
</tr>
<tr>
	<td>2</td>    
	<td>世界</td> 
    <td>http://54.223.166.139:8080/tile/world/{z}/{x}/{y}</td>
<td>XYZ</td><td>png</td>
    <td> osgearth需要 invert_y=true</td> 
</tr>
<tr>
	<td>3</td>    
	<td>城市</td> 
    <td>http://54.223.166.139:8080/tile/city/{z}/{x}/{y}</td>
<td>XYZ</td><td>geojson</td>
    <td> </td> 
</tr>
</table>
