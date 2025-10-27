Database URL: https://c3-sn.lbl.gov/roman_snpit_ou2024
simdex URL: https://c3-sn.lbl.gov/roman_snpit_ou2024

Link to lightcurve wiki (with required columns etc.)
[https://github.com/Roman-Supernova-PIT/Roman-Supernova-PIT/wiki/lightcurve](https://github.com/Roman-Supernova-PIT/Roman-Supernova-PIT/wiki/lightcurve)

What to do about diaobject_position_id: If you're using the position out of DiaObject, then you set diaobject_position_id to Null.
You set diaobject_position_id if you get an improved position with DiaObject.get_position: https://github.com/Roman-Supernova-PIT/snappl/blob/463af9082b404fc62f177e45b8494e52abec1bcc/snappl/diaobject.py#L173

Things we can do now:
* Make sure we can pass all the provenance tags and processes so we can get images and DIAObjects from the database.
* phrosty only: Save updated positions (iterative phot)

Things we will do in the future but have to wait for Rob/snappl:
* Save lightcurve