------------------ SIMPLE DB ABSTRACTION LAYER ------------------
-----------------------------------------------------------------
# SUPPORTED DATABASES: Mysql, Oracle
------------------------------------------------------
# -------- HOW TO USE? -------- #
Just include/require the DB.php file into your project and create a object of the wanted database.
# -------- CONFIG (config/config.php) -------- #
The Config class holds the configurations possible for the API.
    # ERROR MANAGEMENT
        · The API provides you two basic ways of managing erros due to incorrect use of the API function and/or DB errors.
        · Using Exceptions
            Whenever an error is find, a DBException is raised. In the Config class set -- exception_style = true
        · Not using Exceptions
            None exceptions are raised. Instead, you can use the returned values of the funtions to create your own error management system.
    Use the $parameters array variable to select among different options.
        "exception_style":
            TRUE: whenever an error is encountered, a exception is raised.
            FALSE: none exceptions are raised. Instead, you can use the return value of the functions.
        "exception_error_info":
            (only when exception_style = TRUE) Sometimes you may want to use the exception handler system, but when implementing it on a production environment, you don't want the public
            to see the details of the error. Therefore:
            TRUE: detailed exceptions are raised based on the given database server error information.
            FALSE: exceptions with generic messages are raised (you can see these messages in the $exceptions array variable).
------------------------------------------------------
# Database classes:
    mysql/Mysql
    oracle/Oracle

------------------------------------------------------
# EXAMPLE:
    $db = new Mysql(); /* Using Mysql */
    $db = new Oracle(); /* Using Oracle */

    $db->connection("localhost","root","","books"); // Establish connection
    $db->query("SELECT * FROM titles"); // Simple query
------------------------------------------------------------------------------------------------------------
------------------------------------------------------------------------------------------------------------

# Available functions:
    CONNECTION AND QUERYING
        public function connection();
        - Action: Establish a database server connection based on host, username, password, databatename and port.
        - Parameters: ($host,$username,$password,[$database,[$port]]...)
        - Throws: DBException if connection is not possible. => /only exception_style = true/
        - Returns:
          · true: connection established with server
          · false: connection not established with server

        public function query($query);
        - Action: Perfom a SQL query to the database server.
        - Parameters: ($sql)
        - Throws: DBException an error is encountered.
        - Returns:
           · true/Reponse: if the query was executed successfully
              If query is SELECT it returns a Response object; otherwise, true
           · false: otherwise

    RESPONSE
        public function fetch_array();
        - Action: Fetch a result row as an associative
        - Parameters: none
        - Throws: nothing
        - Returns:
            · an associative array according to the result of the fetch row
            · NULL is no rows are found (i.e. the end of the result set)

        public function num_rows();
                - Action: number of rows of the result
                - Parameters: none
                - Throws: nothing
                - Returns: int value representing the number of rows in the response

