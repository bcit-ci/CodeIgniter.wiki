This page lists known issues with the Oracle Database Driver (and it's solution if possible).

<h2>Different queries return the same results</h2>
If you run two different queries in the same script you can run into the problem, that both queries return the same result.

<h3>Example</h3>
<blockquote>
$this->load->database();
$query1 = $this->db->query("SELECT * FROM table1");
$result1 = $query1->result(); // Returns Value of table 1
$query1->free_result();

$query2 = $this->db->query("SELECT * FROM table2");
$result2 = $query2->result(); // Also returns Value of table 2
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