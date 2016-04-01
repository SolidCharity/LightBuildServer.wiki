Signing RPMs
------------

Create a file <code>/etc/lightbuildserver/container/<username>/<projectname>/privateLBSkey</code>. It should be owned by user <code>uwsgi</code>. It is a private key generated with gnupg. The public key should be published on the wellknown key servers.

You also need a file <code>/etc/lightbuildserver/container/<username>/<projectname>/rpmmacros</code>, also owned by user <code>uwsgi</code>

```
%_signature gpg
%_gpg_path /root/.gnupg
%_gpg_name YourName (LBS auto signing) <release@example.org>
%_gpgbin /usr/bin/gpg

%__gpg_sign_cmd %{__gpg} \
    gpg --force-v3-sigs --digest-algo=sha1 --batch --no-verbose --no-armor \
    --passphrase-fd 3 --no-secmem-warning -u "%{_gpg_name}" \
    -sbo %{__signature_filename} %{__plaintext_filename}
```

For the implementation details, see https://github.com/SolidCharity/LightBuildServer/blob/master/lib/BuildHelperCentos.py#L187

Signing Debian packages
------------

similar to RPM packages, see above. there is nothing similar to rpmmacros, so you just need the file <code>/etc/lightbuildserver/container/<username>/<projectname>/privateLBSkey</code>

For the implementation details, see https://github.com/SolidCharity/LightBuildServer/blob/master/lib/BuildHelperDebian.py#L205