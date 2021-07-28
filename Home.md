### home
| Title    | Remark  |
| -------------| -----|
| [Animate](#Animate)||
| [Button](#Button)||
| [Flip Card](#Flip-Card) | |
| [Legend](#Legend)|Legend and Fieldset|
| [pseudo-classes](#pseudo-classes)||
| [Select Option](#Select-Option)||
| [Shadow](#Shadow)||
| [Table](#Table)||
| [Table col color](#Table-col-color)||
| [Table row color](#Table-row-color)||

[Home](#home)
### Animate
```css
@-webkit-keyframes invalid2 {
  from { background-color: red; }
  to { background-color: inherit; }
}
@-moz-keyframes invalid2 {
  from { background-color: red; }
  to { background-color: inherit; }
}
@-o-keyframes invalid2 {
  from { background-color: red; }
  to { background-color: inherit; }
}
@keyframes invalid2 {
  from { background-color: red; }
  to { background-color: inherit; }
}
.invalid2 {
  -webkit-animation: invalid2 1s infinite; /* Safari 4+ */
  -moz-animation:    invalid2 1s infinite; /* Fx 5+ */
  -o-animation:      invalid2 1s infinite; /* Opera 12+ */
  animation:         invalid2 1s infinite; /* IE 10+ */
}
```

[home](#home)
### Button
```css
.limButton	{
background: buttonface;
border-top: 1px solid buttonhighlight;
border-left: 1px solid buttonhighlight;
border-bottom: 1px solid buttonshadow;
border-right: 1px solid buttonshadow;
padding: 1px;
font: menu;
cursor: default;
}
```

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
### Legend
```css
fieldset{
	border-radius:10px;
	box-shadow: 0 0 10px rgba(0,0,0,.3);
	background:#eeeeee;
	border:2px groove threedface ;
	padding-left:5px;
	padding-right:5px;
	padding-bottom:10px;
	margin-left:5px;
	margin-right:10px;
	text-align:center;
}
legend{
	background:#ffffff;
	padding:3px 3px;
	border: 1.5px groove threedface;
	border-bottom:none;
	box-shadow: inset 0 -5px 5px rgba(0,0,0,.2);
	text-shadow: 1px 1px 2px rgba(0,0,0,.3);
	font-weight: bold;
}
```@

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
### Select-Option
```css
select option:nth-child(odd)
{
    background-color: #acd8ff;

}
select option:hover {
  background-color: black;
	color:white;
	font-weight: bold;
}
```


[Home](#home)
### Shadow
```css
.shadow{
   border:2px groove threedface ;
   box-shadow: 0 0 20px rgba(0,0,0,.5);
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
### Table-col-color
```css
#table_data_main tr td:first-child {
	background:#dfffd1;
}
#table_data_main tr td:first-child+td {
	background:#fff0d8;
}
#table_data_main tr td:first-child+td+td {
	background:#dfffd1;
}
#table_data_main tr td:first-child+td+td+td {
	background:#fff0d8;
}
#table_data_main tr td:first-child+td+td+td+td {
	background:#dfffd1;
}
#table_data_main tr td:first-child+td+td+td+td+td {
	background:#dfffd1;
}
#table_data_main tr td:first-child+td+td+td+td+td+td {
	background:#dfffd1;
}
#table_data_main  tr:nth-child(odd) td.locked_left{
	background:#f2f2f2;
}
#table_data_main  tr:nth-child(odd) td.locked_left2{
	background:#f2f2f2;
}
```

[Home](#CSS-Tutorial-List)
### Table-row-color
```css
#table_ptr tr:first-child + tr {
    background: #fff0d8;
}
#table_ptr tr:first-child + tr + tr {
    background: #fff0d8;
}
```
- with range
```css
#table_ptr tr:nth-child(n+3):nth-child(-n+11) {
    background-color: #FFFFCC;
}
```







