All of the indexing is handled by executing rake tasks from the Catalog directory.

The general workflow for **Indexing a New Archive** is as follows:

Test the new RDF and see if it is error-free with this command:

    rake solr_index:archive_test archive=name

If results are good, these files can be indexed into a testing index with this:

    rake solr_index:index_and_test archive=name

 -- or --

    rake solr_index:index archive=name

The first command will index the archive and run some comparisons against pre-existing
data in the main index. The second skips these tests.

An archive that has passed through this process will be indexed, but reside in a testing
index. To view it collex requires an admin user. Log in to collex and access the admin
page. On it is a link that allows temporary use of the testing index, Click it. From that
point on, the testing index will be used for all searching. Be sure to reverse this
setting once testing is done.

Once you are satisfied that the newly indexed archive is good, it must be merged into the
main index. This is done by executing:

    rake solr_index:merge_archive archive=name

When it completes, the new archive will be part of the main index.

**To Add New Items to an Existing Archive**, use the following command:

    rake solr_index:inex archive=name append=true

If you want to **Delete and Existing Archive and Index Records to a New Archive** use the 
following command:

    rake solr_index:index archive=name append=false