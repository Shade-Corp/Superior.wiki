List of coding conventions. I use these. If you use something else, give a valid argument otherwise our code base will be a mess.

Capitalization:
fields: camelCased
methods: camelCased
Classes: SemiCamelCased
objects: camelCased

Use units. Either use a software for unit types, or mention it in comments. Mostly applicable to frc but still useful if your variable isn't being discerning.

Compact one line functions. function(parameter thingy) {this.thing = thingy;}

Expand brackets: function(parameter thingy) {
thingy += thingy;
this.thing = thingy;
}

ATLEAST a line break between every function definition.

If a name is local(this player's death count) and does not ever get referred to by an outside method, you can give a vague name, "death". If this is referred to by other things, (some power that compares death counts to one shot an opponent), be SPECIFIC "playerDeathCount". Up to discretion.
