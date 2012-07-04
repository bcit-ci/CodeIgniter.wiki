[[Category:Libraries::Community]]

[b]Introduction[/b]
With the fpdf library found on [url=http://fpdf.org/]fpdf.org[/url] there is a problem if you want to use it in a loop when you load it as a CI library.
[code]
$this->load->library('fpdf');
$filenames =  array('filename1','filename2');
$filecontents = array('content 1','content 2');
$basepath = dirname(FCPATH);

foreach($filenames as $key=>$filename)
{
    $this->fpdf->AddPage();
    $this->fpdf->SetFont('Arial','B',16);
    $this->fpdf->Cell(40,10,$filecontents[$key]);
    $this->fpdf->Output($basepath.'/pdf/'.$filename.'.pdf');
}
[/code]
This will not have the desired output as the content for the both files will be: content 1. If you extend the fpdf library to add your own header with a logo you will get an error because the fpdf library unsets the image data once it's done with it.

[b]The alteration[/b]
The alteration is not more than moving the content of the FPDF function to an added initialize function. Which makes it possible to do this;
[code]
$this->load->library('fpdf');
$filenames =  array('filename1','filename2');
$filecontents = array('content 1','content 2');
$basepath = dirname(FCPATH);

foreach($filenames as $key=>$filename)
{
    $this->fpdf->initialize('P','mm','A4')
    $this->fpdf->AddPage();
    $this->fpdf->SetFont('Arial','B',16);
    $this->fpdf->Cell(40,10,$filecontents[$key]);
    $this->fpdf->Output($basepath.'/pdf/'.$filename.'.pdf');
}
[/code]
This code will get you the desired effect. The downside for the moment is that you have to use the intialize function even if you load the library only once. This can be prevented by adding the initialize parameters as an array as the second parameter when you load the library. 
[code]
$this->load->library('fpdf',array('P','mm','A4'));
[/code]
This is how libraries like the CI file upload work that is why i called the modified library fpdf CIed

[b]download[/b]
[[File:fpdf.zip]]

[[Category:Contributions::Libraries::Files]]