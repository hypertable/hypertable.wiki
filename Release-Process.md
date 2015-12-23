# Release Process
1. Test
  * Compile on OSX and fix any errors and warnings encountered
  * Make sure regression tests pass on all platforms (including build platforms)
  * Make sure system tests pass
2. Prepare for release
  * Update the `CHANGES` file with the list of changes for the release
  * Modify the `CMakeLists.txt` file to include the new version number
  * Update version number in `conf/cluster.def-EXAMPLE`
  * Check in these changes with log message `Updated for 0.9.x.x release`
3. Merge all changes into `master` branch
4. Tag release
<pre>
git tag -a v0.9.x.x
</pre>
5. Push the changes to official repository
<pre>
git push
git push --tags
</pre>
6. Build the binary packages
<ul>
  <li>Build a release version of the binaries
    <pre>
    cd ~/build/hypertable/release
    cmake -DPHPTHRIFT_ROOT=/usr/src/thrift/lib/php/src -DCMAKE_BUILD_TYPE=Release ~/src/hypertable
    make install</pre>
  </li>
  <li>Build packages on all release platforms
    <pre>package-ht.sh</pre>
    The above script builds packages on each platform as follows:
    * CentOS (`.rpm` and `.tar.bz2`)
      <pre>cd ~/build/hypertable/release
      ~/src/hypertable/bin/src-utils/htpkg --srcdir ~/src/hypertable --thriftdir /usr/src/thrift RPM TBZ2</pre>
    * Debian (`.deb`)
      <pre>cd ~/build/hypertable/release
      ~/src/hypertable/bin/src-utils/htpkg --srcdir ~/src/hypertable --thriftdir /usr/src/thrift DEB</pre>
    * OSX (`.dmg`)
      <pre>cd ~/build/hypertable/release
      ~/src/hypertable/bin/src-utils/htpkg --srcdir ~/src/hypertable --thriftdir /usr/src/thrift PackageMaker</pre>
  </li>
</ul>
7. Upload Python client to Python Package Index
<pre>
cd /opt/hypertable/0.9.x.x/lib/py
python setup.py sdist register upload
</pre>
8. Create source tarball
  <pre>git archive --format=tar --prefix=hypertable-0.9.x.x/ v0.9.x.x | gzip -9 > ~/tmp/hypertable-0.9.x.x-src.tar.gz</pre>
  Note: gzip compress better than bzip2 for hypertable source; the trailing / in the prefix is important.
9. Build source documentation
  <pre>cd ~/build/hypertable/release
  make doc
  cd doc
  tar czvf ~/0.9.x.x-src.tgz html
  </pre>
10. Create release directory on www.hypertable.com machine
  <pre>mkdir ~/download.hypertable.com/packages/0.9.x.x</pre>
11. Upload all tarballs to release directory on www.hypertable.com
  <pre>scp-to-website &lt;tarball> '~/download.hypertable.com/packages/0.9.x.x/'</pre>
12. Upload CHANGES and cluster.def files to release directory on www.hypertable.com
  <pre>cd ~/src/hypertable
  scp-to-website CHANGES '~/download.hypertable.com/packages/0.9.x.x/'
  scp-to-website conf/cluster.def-EXAMPLE '~/download.hypertable.com/packages/0.9.x.x/cluster.def'</pre>
