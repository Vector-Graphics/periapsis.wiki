Periapsis is a solar system generator, but did you know that it's also a solar system creation tool? The .SOLAR files the app exports are actually fully editable JSON, and there's even an in-app JSON editing UI. 

In order to open the JSON editor, hit the big blue button labeled "Open JSON editor".

If you've generated a system, chances are what's in the field that's revealed looks something like this:

### Note: Hitting "Generate!" OVERWRITES this field. Make sure you save your work! Ideally, download it to a file and edit it in Notepad++ or something.

```
{
	"isStar": true,
	"isPlanet": false,
	"luma": 0.004,
	"age": 5000,
	"isPrimary": true,
        "name": "Salibe",
	"planets": [
		{
			"isPlanet": true,
			"isStar": false,
			"star": {
				"$ref": "$"
			},
			"parentbody": {
				"$ref": "$"
			},
			"mass": 0.1,
			"AUSun": 0.5,
			"metal": 0.5,
			"rock": 0.5,
			"ice": 0,
			"gas": 0,
			"moons": []
		},
		{
			"isPlanet": true,
			"isStar": false,
			"star": {
				"$ref": "$"
			},
			"parentbody": {
				"$ref": "$"
			},
			"mass": 0.4,
			"AUSun": 4,
			"metal": 0.6,
			"rock": 0.2,
			"ice": 0.2,
			"gas": 0,
			"moons": [
		        	{
                                        "isPlanet": true,
		        	        "isStar": false,
		         	        "star": {
			                 	"$ref": "$"
		                 	},
			                "parentbody": {
			                 	"$ref": "$[\"planets\"][1]"
			                },
			                "mass": 0.004,
		         	        "AUSun": 4,
			                "metal": 0.6,
		        	        "rock": 0.2,
				        "ice": 0.2,
				        "gas": 0,
				        "distanceFromParent": 0.0003,
             	                        "moons": []
                                }
			]
		}
	]
}
```

This is a SOLAR file, which is a JSON file containing the data of the system. This particular example SOLAR file is also available in the repository as `system.solar`. Use it as a starting point for making your systems!

# General Properties

## isStar : boolean, isPlanet : boolean (Required)

Exactly one of these should be true at once. What these do is rather self-explanatory - they mark the object as either a star or a planet, allowing for binary stars and more.

Example:

```
{
	"isStar": true,
	"isPlanet": false, ...
```
This is the header for a star object.

## parentbody : object (Required in all but the main star)

Contains a reference to the object which the planet or star is directly orbiting (not the star whose system it's in!) Is formatted as an object containing the property `"$ref"`, which is set to a string representing the object's location in the JSON sheet, starting with the main star at `$`, a planets or moons array as `[\"planets\"]` or `[\"moons\"]` respectively (though don't parent an object to a moon, it won't render correctly), followed by the 0-based index into the array in square brackets. 

**Note that planets are indexed in the order they are listed in the sheet, rather than in order of distance; when modifying a generated system, the largest planets are first, like Jupiter and Saturn**. 

An example is `"$[\"planets\"][1][\"moons\"][0]"`, which specifies the 1st moon in listed order of the 2nd planet in listed order orbiting the main star.

This should always refer to the object whose `planets` or `moons` array the working object is a part of.

The complex formatting of this field is done to avoid circular references, which JSON doesn't like for some reason.

Example:

```
	"moons": [
		        {
                               ...
			       "parentbody": {
			                 "$ref": "$[\"planets\"][1]"
			       },
			       ...
                         }
```

This provides a reference from a moon orbiting the 2nd planet to the planet it orbits.

## AUSun : number (Required in all but the main star)

Specifies the distance from the object to its nearest star (other star in the case of the object itself being a star), in units where "1" is the distance Earth would need to be from said star to receive as much stellar energy as it does IRL. (This scale is called the AU☉ scale.)

For moons, this should be the same as the `AUSun` value of the planet they're orbiting.

Example:
```
"AUSun": 1.0,
```
Specifies an AU☉ of 1, placing the object within the Goldilocks zone.

## name : string (Optional except for the main star)

Specifies the name of the object. If no name is specified, the program defaults to the name `Salibe`.

For stars (possibly just the main star), this field is required.

Example:
```
"name": "Ntiscifer",
```
Specifies that the object's name is `Ntiscifer`.

# Core Stellar Properties (required unless otherwise specified)

## luma : number

Specifies the luminosity of the star if it were a main sequence star, in solar luminosities. The mass and temperature will be calculated from this.
You can calculate the mass a given luma results in by opening the debug console in the Periapsis window and inputting `lumaToMass(luma)` where `luma` is replaced with the luma you're testing. Alternatively, you can get a luminosity value from a specified mass with `massToLuma(mass)`. 
Alternatively, in order to manually calculate the mass (in solar masses) of a star, pass this number into the following formula, where ^ represents exponentiation (this is ** in Javascript):
```
    if (luma <= 0.23*(0.42^2.3)){ // low-mass star
        return (luma/0.23)^(1/2.3);
    }
    if (luma > 0.23*(0.42^2.3) && luma <= (1.96^4) ){ // medium-mass star 
        return (luma)^(1/4);
    }
    if (luma > (1.96^4) ){ // high-mass star
        return (luma/1.4)^(1/3.5);
    }
```
An example of the `luma` property:

```
	"luma": 0.004,
```
Specifies that the star's luminosity is 0.004x that of the Sun, making it a red dwarf.

Stars with luminosities greater than 2000, and their resultant supergiants and neutron stars, are not supported.

## trueluma : number (optional)

Should be the same as `luma`, except where the star is a white dwarf, in which case it is 0.

Example:
```
	"trueluma": 0,
```
In the case of a white dwarf, the luminosity of the star is effectively zero.

## age : number

The age of the star, in millions of years. Should not be more than 10200, which is about twice the age of the Sun.

Example:
```
	"age": 4600,
```
Specifies that the age of the star is 4.6 billion years, like with our Sun.
## WD : boolean (optional)

Boolean value, specifies that the star is a white dwarf. 
For ages up to 10200 and stars up to the luminosity of the Sun, this should be false. 

Otherwise, to check whether the star should be a white dwarf (following Periapsis generation rules), determine the age at which a star with the calculated mass (see the `luma` section) would become one using the following formula: `star_lifespan = 12000*mass^-2.5` where ^ represents exponentiation.

Example: 
```
        "luma": 1000,
	"age": 7000,
	"trueluma": 0,
	"WD": true,
```
The characteristics of a white dwarf star, with a `trueluma` of 0.


## isPrimary : boolean

Should be true for the main star of the system, false for all others.

Example:
```
"isPrimary":true,
```
Specifies that the working star is the primary star of the system.

## planets : array

The array containing the objects orbiting the star. Despite the name, these need not all be planets; you can have binary and even triple stars by putting star objects in this array. In `planets` arrays generated by Periapsis, companion stars are first, followed by gas giants, ice giants, rocky planets, and finally dwarf planets.

**Stars that have planets get rendered as their own rows in the generator! This may result in empty spaces if you choose to place a star with planets in-between planets of the main star.**

# Core Planetary Properties (required for all planets)

## star : object

Works the same as `parentbody`, but precisely specifies the star the planet is most directly orbiting. (For example, for a moon of a planet orbiting a red dwarf orbiting a yellow dwarf, the `star` property would reference the red dwarf.

Example:
```
		         	        "star": {
			                 	"$ref": "$"
		                 	},
			                "parentbody": {
			                 	"$ref": "$[\"planets\"][1]"
			                },
```
Specifies that the object is orbiting the main star's second planet, but that it's in the system of the main star.

## mass : number

Specifies the mass of the planet in Earth masses.

Example:
```
			"mass": 0.1,
```
Specifies that the planet's mass is 0.1x that of Earth.

## metal : number, rock : number, ice : number, gas : number

Specify the proportions of 4 types of materials in the planet's interior. Any amount of `gas` will make the planet a gas giant or ice giant (depending on whether there is also `ice`). Non-giant planets with `ice` can have subglacial life.

All values must add up to 1.

Example:

```
			"metal": 0.6,
			"rock": 0.2,
			"ice": 0.2,
			"gas": 0,
```

Specifies that the planet is composed to 60% metal, 20% rock, 20% ice, and 0% gas, making it an icy terrestrial planet.

## moons : array

The array containing the objects orbiting the planet. These should all be planets (moons are considered planets in this system). In `planets` arrays generated by Periapsis, moons may not necessarily be in order of distance. 

Must be specified, even if it is blank.

# Optional Planetary Properties

## magneticField : boolean

Specifies whether the planet has a magnetic field.

Defaults to false if not specified.

## atmothickness : number

Specifies the atmospheric pressure at sea level - 1 is Earth's atmosphere, Venus is around 92. For no atmosphere, set this to 0.

Defaults to 0 if not specified.

## atmobasegas : string (options)

Can be `"none"` for no atmosphere, or `"carbondioxide"` or `"nitrogen"` if the atmosphere is present. Indicates the gas that makes up the majority of the atmosphere. Venus and Mars have atmospheres mostly made of carbon dioxide, while Earth, Titan, and Pluto have atmospheres mostly made of nitrogen. 

Defaults to `"none"` if not specified.

Example:

```
"atmothickness": 92,
"atmobasegas": "carbondioxide",
```

Specifies a Venus-like atmosphere in regards to composition and thickness.

## greenhouseEffect : number

Specifies, in the form of a multiplier ranging from 1 to any number higher than 1, how much warmer the planet is made by its atmosphere. Earth is around 1.13, as its average temperature (288 K) is 1.13x what it would be without a greenhouse effect (about 255 K). Values larger than 2 indicate a runaway greenhouse effect, like with Venus' atmosphere.

Defaults to 1 if not specified.

Example:
```
"greenhouseEffect": 2.3,
```
Specifies a runaway greenhouse effect like that of Venus.

## liquid : number (options)

Can be -1 to indicate no liquid (only use with a `liquidCoverage` of 0 as well), 0 to indicate water, or 1 to indicate liquid methane (methanum). 
Use the dev console on Periapsis and type in `water.melting`, `methanum.melting`, `boiling(atm,methanum)`, and `boiling(atm,water)` (where atm is your surface pressure) to get info on either liquid in your given conditions.

Defaults to -1 if not specified.

Example:
```
"liquid": 1,
```
Indicates that the planet's surface liquid is methane.

## liquidCoverage : number

Specifies how much of the surface (where 1 is the whole surface and 0 is no surface area at all) the specified liquid covers. For Earth this is around 0.7. For Titan, it's around 0.01.

Defaults to 0 if no value is specified.

## geoactive : boolean

Specifies whether the planet has ongoing geological activity. For Earth and Titan, this is `true` because of plate tectonics and cryovolcanism respesctively, and same for Europa due to its internal activity and subsurface ocean. For Mars, this is `false`, as its last volcanic eruption was millions of years ago. If a planet is geologically active, it can have life.

Defaults to `false` if no value is specified.

## life : number (options)

Must be 0, 1, or 2. Indicates the kind of life on the planet, where 0 is no life, 1 is single-celled life, and 2 is complex lifeforms in complex ecosystems like on Earth.

Defaults to 0 if not specified.

## lifeLocation : string (options)

Must be `"subglacial"` or `"surface"`, and allows it to be specified that life on an ice planet exists below the surface. (On rocky planets with oceans, like Earth, this is `"surface"`.)

Defaults to `"undefined"` if not specified (though this doesn't actually break anything).

## civ : boolean

Specifies whether the planet has a civilization on it. This does nothing except add "Is a homeworld" to the planet description. Defaults to `false` if not specified.

 