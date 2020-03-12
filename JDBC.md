Example to Connect Java Application with Oracle database
C:>set classpath=c:\folder\ojdbc8.jar;
C:>set classpath=c:\folder\mysql-connector-java-5.0.8-bin.jar;
* `import java.sql.*;  `
* `class OracleCon{  `
* `public static void main(String args[]){  `
*    `try{  `
*  	`//ORACLE`
* `Class.forName("oracle.jdbc.driver.OracleDriver");  `
* 	`Connection con=DriverManager.getConnection(`
* 	`"jdbc:oracle:thin:@localhost:1521:xe","system","oracle");    `

* 	`//MySQL`
* `Class.forName("com.mysql.jdbc.Driver");  `
* `Connection con=DriverManager.getConnection(  `
* `"jdbc:mysql://localhost:3306/sonoo","root","root");  `

* 	`Statement stmt=con.createStatement();  `
* 	`ResultSet rs=stmt.executeQuery("select * from emp");  `
* 	
* `while(rs.next())  {`
* 	`//System.out.println(rs.getInt(1)+"  "+rs.getString(2)+"  "+rs.getString(3));  	`
* 	`// or`
* `long id = resultSet.getLong("ID");`
* `String name = resultSet.getString("NAME");`
* `BigDecimal salary = resultSet.getBigDecimal("SALARY");`
* `Timestamp date = resultSet.getTimestamp("CREATED_DATE");`
* 	`}`
* `Date date = Calendar.getInstance().getTime();  `
* `DateFormat dateFormat = new SimpleDateFormat("yyyy-mm-dd hh:mm:ss");`
* 	`System.out.print(sdf.format(date));// format the date using the specified pattern`

* `con.close();  `
*         `}catch(Exception e){ System.out.println(e);}  `
*      `}  `
* `}`
