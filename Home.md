[Pettswood]: https://github.com/agmenc/pettswood#readme
[Hand-wavy explanation]: http://agmenc.github.com/Pettswood/index.html

### What is *Pettswood*?
*Pettswood* runs executable documentation: human-readable specs written by users, that run against your code as tests. These tests are expressed in HTML and viewed in a web browser. Here's an example:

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

### For bright colours and nice diagrams, see the [Hand-wavy explanation]
