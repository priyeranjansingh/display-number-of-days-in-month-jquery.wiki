Welcome to the display-number-of-days-in-month-jquery wiki!

Javascript provide in built date function to achieve this.
Below is jquery/javascript code how to achieve this.
<script type="text/javascript">
 var days = new Date(year,month,0).getDate();
 console.log("number of days",days);
</script>

