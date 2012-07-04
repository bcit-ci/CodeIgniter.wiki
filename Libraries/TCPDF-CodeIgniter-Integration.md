[[Category:Contributions::Applications::TCPDF]]
[[Category:Contributions::Libraries::Files]]
[[Category:Contributions::Libraries::PDF]]
[[Category:Libraries::Community]]

[h2]Making TCPDF work with CodeIgniter[/h2]

1) Create a [b]3rdparty[/b] folder inside your application folder:
```php
application/3rdparty
```

2) [url=http://sourceforge.net/project/showfiles.php?group_id=128076]Download TCPDF[/url] and extract it into the [b]3rdparty[/b] folder you just created. You should now have:
```php
application/3rdparty/tcpdf/...
```

3) Download the [url=http://codeigniter.com/wiki/5b16a3c51a694839b3470eaa8d838b2e/]TCPDF integration library[/url] and install it in your application folder:
```php
application/config/tcpdf.php
application/libraries/pdf.php
```

4) Configure the tcpdf.php config file as needed

5) Test controller:
```php

class pdf_test extends Controller {

    function pdf_test()
    {
        parent::Controller();
    }

    function tcpdf()
    {
        $this->load->library('pdf');

        // set document information
        $this->pdf->SetSubject('TCPDF Tutorial');
        $this->pdf->SetKeywords('TCPDF, PDF, example, test, guide');
        
        // set font
        $this->pdf->SetFont('times', 'BI', 16);
        
        // add a page
        $this->pdf->AddPage();
        
        // print a line using Cell()
        $this->pdf->Cell(0, 12, 'Example 001 - â‚¬Ã Ã¨Ã©Ã¬Ã²Ã¹', 1, 1, 'C');
        
        //Close and output PDF document
        $this->pdf->Output('example_001.pdf', 'I');        
    }
}

```