[[Category:Plugin::Data Conversion]]

This is a simple plugin to create excel output.

[code]&lt;?php if (!defined('BASEPATH')) exit('No direct script access allowed');

/*
* Excel library for Code Igniter applications
* Author: Federico Ramírez a.k.a fedekun a.k.a lenkun - Feb 2010
*/

function to_excel($array, $filename='out') {
    header('Content-type: application/vnd.ms-excel');
    header('Content-Disposition: attachment; filename='.$filename.'.xls');
    
    echo '<table><tr>';
    foreach($array[0] as $key=>$val)
        echo '<th>'.$key.'</th>';
    echo '</tr>';
    
    foreach($array as $key=>$val)
        _writeRow($val);
    
    echo '</table>';
}

function _writeRow($row, $isHeader=false) {
    echo '<tr>';
    foreach($row as $r) {
        if($isHeader)
            echo '<th>'.$r.'</th>';
        else
            echo '<td>'.$r.'</td>';
    }
    echo '</tr>';
}[/code]

Example usage

[code]to_excel($this->model->getUsersAsArray());[/code]