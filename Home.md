### home
| Title    | Remark  |
| -------------| -----|
| [Flip Card](#Flip-Card) | |
| [pseudo-classes](#pseudo-classes)||
| [Table](#Table)||

[home](#home)
### Flip-Card
```css
.flip3D{ width:250px; height:250px; margin:10px; float:left; }
.flip3D > .front{
	position:absolute;
	text-align:center;
	-ms-transform: perspective( 650px ) rotateY( 0deg );
	background:#d6e7e2; width:250px; height:250px; border-radius: 30px;
	-ms-backface-visibility: hidden;
	backface-visibility: hidden;
	transition: -ms-transform .5s linear 0s;
	transition: transform .5s linear 0s;
}
.flip3D > .back{
	position:absolute;
	text-align:center;
	-ms-transform: perspective( 650px ) rotateY( 180deg );
	background: #daeac8; width:250px; height:250px; border-radius: 30px;
	-ms-backface-visibility: hidden;
	backface-visibility: hidden;
	transition: -ms-transform .5s linear 0s;
	transition: transform .5s linear 0s;
}
.flip3D:hover > .front{
	-ms-transform: perspective( 600px ) rotateY( -180deg );
}
.flip3D:hover > .back{
	-ms-transform: perspective( 600px ) rotateY( 0deg );
}
```

[home](#home)
### pseudo-classes
```css
p:nth-child(even){
  background : yellow
}
p:nth-child(odd){
  background : blue
}
table tr:nth-child(odd) td{
   backgound : yellow
}
#table_data tr td:nth-child(1){
    background: #e7e7e7;
}
```

[Home](#home)
### Table
- set the table `max-width:100%;` and `white-space:nowrap;` can help you autofit your table width with its content
```css
.table{
  font-family:"Tempus Sans ITC";
  border-collapse:collapse;
  max-width:100%;
  white-space:nowrap;
}
.table th{
  border:1px solid black;
  font-size: 15px;
  text-align: center;
  padding:5px 5px 5px 5px;
  background: lightblue;
}
.table td{
  border:1px solid black;
  font-size: 18px;
  text-align: center;
  padding:5px 5px 5px 5px;
  background: white;
  cursor: pointer;
}
.table tr:nth-child(odd) td{
  background:#d1ffd4;
}
/* hover whole row*/
.table tr:hover td{
  background:#f7f091;
}
/* hover a cell*/
.table tr td:hover {
  background:#f7f091;
}
```
[Home](#CSS-Tutorial-List)









