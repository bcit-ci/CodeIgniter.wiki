This page lists known issues with the Oracle Database Driver (and it's solution if possible).

<h2>Connection Parameters</h2>

<p>Not all of the parameters in <strong>application/config/database.php</strong> are used as one might expect.  Namely, <strong>$db['default']['database']</strong> isn't used at all.  The value used for <strong>$db['default']['hostname']</strong> depends on whether the Oracle client's <strong>tnsnames.ora</strong> file exists and contains information about the database to be used.  If the file exists and is configured for the intended database, this parameter should be set to the symbolic name.  Otherwise, it should be set to a single string of the connection parameters that <strong>tnsmames.ora</strong> would normally contain.</p>

<p>An example of connection parameters for the latter case:</p>

<blockquote>
$db['default']['hostname'] = '(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=dbhost.example.com)(PORT=1521))(CONNECT_DATA=(SID=dbsid)))';
$db['default']['username'] = 'dbuser';
$db['default']['password'] = 'dbpassword';
$db['default']['database'] = ''; // not used by this Oracle driver
$db['default']['dbdriver'] = 'oci8';
</blockquote>

<p>In this case, the appropriate values need to be set for the <strong>HOST</strong>, <strong>PORT</strong>, and <strong>SID</strong> keywords in the <strong>hostname</strong> parameter.

<h2>Different queries return the same results</h2>
If you run two different queries in the same script you can run into the problem, that both queries return the same result.

<h3>Example</h3>
<blockquote>
$this->load->database();
$query1 = $this->db->query("SELECT * FROM table1");
$result1 = $query1->result(); // Returns Value of table 1
$query1->free_result();

$query2 = $this->db->query("SELECT * FROM table2");
$result2 = $query2->result(); // Also returns Value of table 1
</blockquote>

<h3>Solution</h3>
In file <b>codeigniter/database/driver/oci8/oci8_driver.php</b> you should change the lines
<blockquote>
function _set_stmt_id($sql)
    {
        if ( ! is_resource($this->stmt_id))
        {
            $this->stmt_id = ociparse($this->conn_id, $this->_prep_query($sql));
        }
    }
</blockquote>
to
<blockquote>
function _set_stmt_id($sql)
    {
        $this->stmt_id = ociparse($this->conn_id, $this->_prep_query($sql));
    }
</blockquote>

[[Category:Library::Database::Oracle]] | [[Category:Libraries::Database::Oracle]] | [[Category:Contributions::Libraries::Database::Oracle]]