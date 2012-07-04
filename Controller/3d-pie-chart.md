[[Category:Controller::Charts]] | [[Category:Controller::Community]]

<h3>3D Pie Chart Library</h3>
This library is an implementation of the [url=http://www.peters1.dk/webtools/php/lagkage.php?sprog=en]Script to 3D pie chart with PHP[/url] by [url=http://www.peters1.dk]Rasmus Petersen[/url] - all credits go to him.

[b]My changes[/b]
* Accepts data and labels as arrays
* Allows TTF fonts in the labels (optional)
* Handles direct stream output or save to file

[h3]Requirements[/h3]
* GD 2.0.1 or later
* PNG Support

[h3]Output[/h3]
[[Image:3d-pie-chart.png]]

[h3]Controller[/h3]
[code]$this->load->library('piechart');

// Set variables etc
$this->piechart->showLabel(true);
$this->piechart->showPercent(true);
$this->piechart->showParts(true);
$this->piechart->setWidth(250);
$this->piechart->setFont('c:/wamp/www/classroombookings/tahoma.ttf', 9);
$this->piechart->setLegend('round');
$this->piechart->setData( array(14,5,11,10,20) );
$this->piechart->setLabels( array('Room 14','ICT Suite','Room 13','Study Centre','Technology Suite') );

// Make unique filename
$hash = md5("report-pie-".$this->school_id);

// Generate pie and save it
$this->piechart->Generate("webroot/images/reports/$hash.png");
        
$layout['title'] = 'Reports';
$layout['showtitle'] = $layout['title'];
$layout['body'] = $this->load->view('reports/reports_index', NULL, True);
$layout['body'] .= '<img src="webroot/images/reports/'.$hash.'.png">';
        
$this->load->view('layout', $layout);[/code]

[h3]Download[/h3]
[[File:Piechart.zip]]

[h3]Reference[/h3]
[url=http://webspacehosting.com]Hosting[/url] Wiki Sample
[url=http://www.besttermpaper.com]research papers[/url]: Piechart Sample