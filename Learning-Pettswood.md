[Hand-wavy explanation]: http://agmenc.github.com/Pettswood/index.html

### Specs
Specs are expressed as tables in HTML files. When they are executed, colour is used to highlight passing and failing assertions within the test. To understand where specs are useful, and how they are processed, see the [Hand-wavy explanation].

### Anatomy of a Spec

<div id="wiki-rightbar">
<table>
<tr>
<td>mixins</td>
<td>UserAdmin</td>
<td>Database</td>
</tr>
</table>
</div>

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