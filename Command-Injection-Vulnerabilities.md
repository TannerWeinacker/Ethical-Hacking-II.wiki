## Command Injection Vulnerabilities 
For this lab, we used a file called grepper.php source: Devin Paden
```
<form id="logform" method="post">
<div>Search Term: <input type="text" name="search"><div>
</select>
<div class="full-width"></br>
  <button type="submit">Search</button>
</div>
</form>
<?php
if(isset($_POST['search'])) {
  $searchterm=$_POST['search'];
  echo "<div>";
  echo "<h1>Searchterm:" . $searchterm . "</h1>";
  echo "</div>";

  echo "<pre>";
  passthru("cat /usr/share/wordlists/rockyou.txt | grep " . $searchterm);
  echo "</pre>";
}
?>
```

### What is Grepper  
Grepper uses posts so the searches for the rockyou.txt file will not be seen in the URL  
### Adding our own Spice to Grepper  
In this case, I used the same Shell_exec PHP variable  
![image](https://user-images.githubusercontent.com/70591825/190029053-64c5202b-f3c0-42af-bf30-034144e23452.png)

