Welcome to the planing wiki!

mention @pierfort123

<-- Document relatif aux Xml temp.. sur page html-->
 *  verif comment est ecris le script qui n'apparais pas sur la page wiki
<script>
```
<?xml version="1.0" encoding="${encoding}" ?>
<%@ page language="java" contentType="text/html; charset=${encoding}" pageEncoding="${encoding}"%>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
    <head>
        <meta http-equiv="Content-Type" content="text/html; charset=${encoding}" />
        <title>Insert title here</title>
    </head>
    <body>
        ${cursor}
    </body>
</html>
```

</script>

<-- et voici la template JSP Xhtml *.*-->

<script>
${:import(org.junit.Test, org.junit.Assert)}

@${testType:newType(org.junit.Test)}
public void ${testName}() {
    Assert.fail("Not yet implemented");${cursor}
}

</script>

