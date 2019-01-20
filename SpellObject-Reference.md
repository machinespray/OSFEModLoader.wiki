Lua reference for SpellObjects(incomplete).
<table>
<tr>
<th>Type</th>
<th>Name</th>
<th>Description</th>
</tr>
<tr>
<td>int</td>
<td>mana</td>
<td>mana cost of spell</td>
</tr>
<tr>
<td>string</td>
<td>animObj</td>
<td></td>
</tr>
<tr>
<td>string</td>
<td>animMark</td>
<td></td>
</tr>
<tr>
<td>string</td>
<td>animShot</td>
<td></td>
</tr>
<tr>
<td>string</td>
<td>animWarning</td>
<td></td>
</tr>
<tr>
<td>string</td>
<td>introSound</td>
<td></td>
</tr>
<tr>
<td>string</td>
<td>castSound</td>
<td></td>
</tr>
<tr>
<td>string</td>
<td>shotSound</td>
<td></td>
</tr>
<tr>
<td>string</td>
<td>warningSound</td>
<td></td>
</tr>
<tr>
<td>bool</td>
<td>hitAllies</td>
<td>Allies currently unimplemented?</td>
</tr>
<tr>
<td>bool</td>
<td>hitEnemies</td>
<td>Determines if spell hits enemies(relative to caster)</td>
</tr>
<tr>
<td>bool</td>
<td>hitSelf</td>
<td>Determines if spell hits caster</td>
</tr>
<tr>
<td>bool</td>
<td>hitStructures</td>
<td>Determines if spell hits structures</td>
</tr>
<tr>
<td>bool</td>
<td>anchor</td>
<td>Determines if spell prevents caster from moving for cast duration</td>
</tr>
<tr>
<td>bool</td>
<td>channel</td>
<td>Determines if spell casts are cancelled on movement</td>
</tr>
<tr>
<td><a href="https://github.com/machinespray/OSFEModLoader/wiki/DamageTypes">DamageType</a></td>
<td>damageType</td>
<td>enum that represents properties of a spell's damage</td>
</tr>
</table>