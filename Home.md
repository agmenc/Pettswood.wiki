[Pettswood]: https://github.com/agmenc/pettswood#readme

### What is *Pettswood*?
*Pettswood* runs executable documentation: human-readable specs written by users, that run against your code as tests. These tests are expressed in HTML and viewed in a web browser

**A test users can understand:**

<table>
    <tbody>
    <tr class="fixture">
        <td colspan="3">Address Validation Rules</td>
    </tr>
    <tr class="names">
        <td>Name</td>
        <td>Age</td>
        <td>Postcode</td>
        <td>Errors</td>
    </tr>
    <tr>
        <td>Bob</td>
        <td>27</td>
        <td>NW1 6JY</td>
        <td>N/A</td>
    </tr>
    <tr>
        <td>Sue</td>
        <td>-5</td>
        <td>SE16 3RE</td>
        <td>Invalid age: -5</td>
    </tr>
    <tr>
        <td>Fred</td>
        <td>31</td>
        <td>gorilla</td>
        <td>Invalid postcode: gorilla</td>
    </tr>
    </tbody>
</table>

### Why?
* Non-coders can write specs for you, in a language they understand.
* Specs are often written collaboratively, bringing together the language and understanding of developers and stakeholders.
* Specs are executed, so they encourage only good, clear requirements from the stakeholders.
* A spec is run as a test, so it must be kept up-to-date to pass. This "living documentation" will never become stale, and always accurately represent the state of the system.
* ... and all the usual reasons you might want tests.

### Why not?
* If your audience are coders, using the same language, just use code.