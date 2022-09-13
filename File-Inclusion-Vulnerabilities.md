# File Inclusion Vulnerabilities
In this week's lab, we worked with LFI and RFI
## What is LFI
LFI is Local File Inclusion, meaning a local file that an attacker uses to gain access to directories or files that the attacker otherwise would not have access to
### LFI example
```
<a href="index.php?page=page1.html"><button>page1</button></a><br/>
<a href="index.php?page=page2.html"><button>page2</button></a><br/>
<a href="index.php?page=page3.html"><button>page3</button></a><br/>
<?php
$page = $_GET['page'];
echo "<div>";
if(isset($page))
{
  
  include("$page");
}
else
{
  echo "<p>select a page</p>";
}
echo "</div";
?>
```
### How to test LFI
Run your own PHP server using the command  
`php -S 127.0.0.1`
This will allow you to go to the site and see the page that you have created  
Once here, you can add to the URL, for example:  
 `127.0.0.1:9000/index.php?page=/etc/passwd`  

## What is RFI
RFI is remote file inclusion, basically the same as LFI but remote ;)  
If you are using RFI, you can host your own server with a PHP file on it that looks like this  
![image](https://user-images.githubusercontent.com/70591825/190028443-024f074b-49a3-406a-949f-6683989cd7be.png)  
And it will come out looking like this  

![image](https://user-images.githubusercontent.com/70591825/190028529-0fdd4743-1ad3-4074-a0bc-7a6d10f19957.png)

### PHP syntax help
https://www.php.net/manual/en/function.shell-exec.php



