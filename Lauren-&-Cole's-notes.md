Database URL: https://c3-sn.lbl.gov/roman_snpit_ou2024

simdex URL: https://c3-sn.lbl.gov/roman_snpit_ou2024

November DB URL (don't use yet): https://c3-sn.lbl.gov/roman_snpit_nov2025

Link to lightcurve wiki (with required columns etc.)
[https://github.com/Roman-Supernova-PIT/Roman-Supernova-PIT/wiki/lightcurve](https://github.com/Roman-Supernova-PIT/Roman-Supernova-PIT/wiki/lightcurve)

What to do about diaobject_position_id: If you're using the position out of DiaObject, then you set diaobject_position_id to Null.
You set diaobject_position_id if you get an improved position with DiaObject.get_position: https://github.com/Roman-Supernova-PIT/snappl/blob/463af9082b404fc62f177e45b8494e52abec1bcc/snappl/diaobject.py#L173

Things we can do now:
* Make sure we can pass all the provenance tags and processes so we can get images and DIAObjects from the database.
* phrosty only: Save updated positions (iterative phot)
* Save lightcurve

## Rob's wisdom on implementing all the provenance stuff:
I would recommend having all of the following arguments (it's a lot):
* --image-provenance-tag
* --image-process
* --diaobject-id
* --diaobject-provenance-tag
* --diaobject-process
* (maybe other ways to identify diaobject)
* --ltcv-provenance-id
* --ltcv-provenance-tag
* --ltcv-process
* --create-ltcv-provenance bool, default False

First: get your object.  Pass all of the --diaobject arguments to DiaObject.get_object.  You don't have to do any verification yourself, that function should do it.  (If it doesn't we should fix that.)  You get back a DiaObject

Next, pass all of the --image thingies to ImageCollection.get_collection() .  Again, you don't have to verify yourself, that function should do it if you're doing it right.

Use the find_images method of the image collection to get your images.
You can pull the image provenance out of one of the returned images (just look at the provenance_id attribute) for making your upstreams for your own provenance.

So, you don't have a whole lot of work to do for getting stuff in the first place, except where refactoring is needed.  You don't need to do any checks that the right things are there.

The harder part is on output.

First, if --create-ltcv-provenance is false, then ensure that either --ltcv-provenance-id is given, or both of --ltcv-provenance-tag and --ltcv-process is given.  Based on what you got, call either Provenance.get_by_id(), or Provenance.get_provs_for_tag() , to get the Provenance object for your lightcurve.  If you don't get one, that's an error.  If you do, look at the id property to get the id of that provenance.

If --create-ltcv-provenance is true, then that's scary, because you're going to write provenances to the database.  You have to build a Provenance object (with Provenance.get()), and you have to pass it all the right stuff.  Set your process based on what was passed in --ltcv_process (with something like 'phrosty' as a default).  In particular, the upstreams need to include Provenance objects for both the images and the object.  (You can use Provenance.get_by_id to get those, and you can get the ids by looking at the provenance_id attribute of the DiaObject, and of an image, respectively.)  Also make sure to do params right.
Once you have that provenance, call its save_to_db method, setting the tag argument with what was passed on the command line.  Read the docstring on that and think about what you want to do with exists.  Be VERY careful, and probably just don't use, replace_tag.

It's an error to pass both --create-ltcv-provenance and --ltcv-provenance-id on the command line.

Re: find_images for finding images, you may want to have additional arguments for figuring out what are templates and what are science images.  If you want to pass a list of images to use (like you do now), you can use the get_image method of your image collection to get images, just like you do right now.


## More Rob wisdom, some of this repeats the above:

For sanity, it would be good if campari and phrosty had the same command-line arguments for the same things.  These are my recommendations:
* --image-provenance-tag
* --image-process
* --diaobject-id
* --diaobject-provenance-tag
* --diaobject-process
* (maybe other ways to identify diaobject)
* --diaobject-position-provenance-tag (if this is None, it means use the position in the DiaObject)
* --diaobject-position-process
* --ltcv-provenance-id
* --ltcv-provenance-tag
* --ltcv-process
* --create-ltcv-provenance bool, default False


Also:
* --image-collection (default snpitdb)
* --image-subset (default None)
* --diaobject-collection (default snpitdb)
* --diaobject-subset (default None)

## Provenance tags and processes

|     tag      |             process             |            provenance_id             |
|--------------|---------------------------------|--------------------------------------|
| ou2024       | load_ou2024_diaobject           | fdde8181-dc30-1ac7-2dd1-0f75b0279537 |
| ou2024_truth | ou2024_diaobject_truth_position | 057fd685-11f6-605f-492b-98912f2d8e8b |
| ou2024       | load_ou2024_image               | 305dbfc3-bbb4-8dde-f008-e616e3625e51 |
| ou2024       | load_ou2024_segmap              | 91be1351-d5e1-31b1-d131-7e1638b3a2fe |