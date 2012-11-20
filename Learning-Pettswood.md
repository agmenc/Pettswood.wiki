[Hand-wavy explanation]: http://agmenc.github.com/Pettswood/index.html

### Specs
Specs are expressed as tables in HTML files. When they are executed, colour is used to highlight passing and failing assertions within the test. To understand where specs are useful, and how they are processed, see the [Hand-wavy explanation].

### Anatomy of a Spec

***

[[Concepts#Mixins]]

<table id="wiki-rightbar">
<tr>
<td>mixins</td>
<td>UserAdmin</td>
<td>Database</td>
</tr>
</table>


***

Simple [[Concepts]]

<table>
<tr>
<td>login as</td>
<td>user administrator</td>
</tr>
</table>

***

[[MultiRow Tables]]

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

***

[[Results]]

<table><tbody><tr><td class="Setup">Results:</td><td class="Fail">Pass: 5 Fail: 1 Setup: 28 Exception: 10</td></tr></tbody></table>