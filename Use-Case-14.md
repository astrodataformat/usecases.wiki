# Representing Structured Metadata and Data

([msdemlei](https://github.com/msdemlei))

This is probably fairly related to use cases 3, 4, and 9, but I'd like
to make this explict.

In many parts of astronomy, there are sequences of complex (in the sense of
not plain integers, floats, or strings) objects.  We want to represent these.
Note that sequences of atomic objects and single complex objects are
contained by this as special cases.

Some examples:

<dl>
<dt>Photometry Point</dt>
<dd>This is at least a value, bandpass, unit
plus possibly errors, a zero point (with an error of its own, a type), 
all kinds of provenance-related
information (waveband, aperture...), etc. 
(see the <a href="http://ivoa.net/documents/PHOTDM/index.html">IVOA Photometry DM</a> for
an attempt to capture some of this); note that, for instance, multiple
sets of errors (e.g., estimated in various ways) are conceivable.</dd>

<dt>A photometric time series or an SED</dt>
<dd>That's a sequence of photometry points (plus some global metadata)</dd>

<dt>A catalog of SEDs</dt>
<dd>That would be a sequence of such sequences (plus some additional
global metadata)</dd>

<dt>Source extracted photmetry</dt>
<dd>When different methods of estimating magnitudes during source extraction
(e.g., different apertures, PSF fitting, etc) are used, every object extracted
will have several photometry points, which would be "in one row", if you 
will.  The same structure (with a somewhat different metadata) results
from multi-band photometry.</dd>

<dt>Astrometric reduction</dt>
<dd>A single line in a catalog contains multiple astrometric reductions.
Each of these is an object having a position, its derivative, the associated
errors, mean epoch, coordinate system metadata (reference system, reference
position, epoch).  Some pieces of information (e.g., the mean epoch) might 
be shared between instances).  In case you're wondering: 
<a href="http://dc.zah.uni-heidelberg.de/tableinfo/arihip.main">Here's a non-contrived table</a>
that contains such things.</dd>

<dt>Provenance</dt>
<dd>Provenance talks about how a piece of data was produced.  There's  
<a href="http://www.w3.org/TR/prov-overview/">W3C work on this</a>.  
For what's at 
hand, the most important piece is the activitiy (for instance, stacking).  This
has parameters (for instance, the input images).  So, to represent the
provenance of a stacked image, we need to represent a sequence of activities,
each of which contains a sequence of parameters, each of which is a compound of
(something like) name, role, value, format (plus, for things that are not
images things like unit, semantic tags, etc.).  See also the 
<a href="http://ivoa.net/documents/SimDM/20120503/index.html">IVOA Simulation DM</a>,
which contains similar modelling, except they add something like prototypes so
the actual parameter type can be simpler.</dd>

<dt>Source references</dt>
<dd>In particular projects integrating data from many sources profit
from machine-readable in-data declarations of what should be referenced
when the data is used.  In 
<a href="http://www.ivoa.net/documents/latest/VOResource.html">VO Resource</a>,
such references are modelled as pairs for a string and a format 
tag (bibcode, free text, doi) in vr:Source.  In practice it turned out 
that one source per dataset was too restrictive, so again a dataset would
have a sequence of complex objects.
</dd>
</dl>

As tables may have billions of rows, it'd be great if per-instance
overhead of representing (presumably annotating) this kind of structure
could be low to neglible.
