<html><body>
<!--StartFragment-->
        <p class="msonormal" style="margin-bottom: 0cm" lang="en-US"><font face="Segoe UI, sans-serif"><font style="font-size: 10pt" size="2"><i>Version 0.12</i></font></font></p>
        <h1 id="introduction" style="color: rgb(9, 89, 138); margin-top: 50px; margin-bottom: 20px; border-top: 2px solid rgb(9, 89, 138); border-bottom: 2px solid rgb(9, 89, 138); padding: 10px 20px; background-color: rgb(239, 248, 253); font-family: &quot;Segoe UI&quot;, &quot;Lucida Grande&quot;, &quot;Trebuchet MS&quot;, Arial, &quot;lucida sans unicode&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial; --darkreader-inline-color: #6fc2f6; --darkreader-inline-border-top: #0d80c6; --darkreader-inline-border-bottom: #0d80c6; --darkreader-inline-bgcolor: #1d2021;" data-darkreader-inline-color="" data-darkreader-inline-border-top="" data-darkreader-inline-border-bottom="" data-darkreader-inline-bgcolor="">10.
          Pairing &amp; Authenticating</h1>
        <p class="msonormal" style="margin-top: 0.08cm; margin-bottom: 0.4cm" align="justify">
          <font style="font-size: 12pt" size="3"><font style="--darkreader-inline-color: #e8e6e3;" data-darkreader-inline-color="" color="#000000"><font face="Segoe UI, sans-serif"><span lang="en-US">Starting with i</span></font></font><font style="--darkreader-inline-color: #e8e6e3;" data-darkreader-inline-color="" color="#000000"><font face="Segoe UI, sans-serif"><span lang="en-US"><span style="font-weight: normal">OS
                    10.</span></span></font></font><font style="--darkreader-inline-color: #e8e6e3;" data-darkreader-inline-color="" color="#000000"><font face="Segoe UI, sans-serif"><span lang="en-US">2, AppleTV has forced device authentication.
                  First, the AppleTV must register (pair) the device (only once)
                  and then pairing must be verified at every RTSP connection.
                  Most data are exchanged using Apple’s binary </span></font></font><font style="--darkreader-inline-color: #e8e6e3;" data-darkreader-inline-color="" color="#000000"><font face="Courier New"><span lang="en-US"><b>plist</b></span></font></font><font style="--darkreader-inline-color: #e8e6e3;" data-darkreader-inline-color="" color="#000000"> </font><font style="--darkreader-inline-color: #e8e6e3;" data-darkreader-inline-color="" color="#000000"><font face="Segoe UI, sans-serif"><span lang="en-US">format.</span></font></font></font></p>
        <p class="msonormal" style="margin-top: 0.08cm; margin-bottom: 0.4cm" lang="en-US" align="justify"> <font face="Segoe UI, sans-serif"><font class="msonormal" style="font-size: 12pt" size="3">It’s critical that the whole
              exchange (maybe except the /pair-pin-start) is done with the same
              socket, so make sure your HTTP library uses keep-alive (it is not
              mandatory, for AppleTV, to send the Connection: keep-alive, just
              make sure the HTTP tool you use does not close the connection once
              it has received an answer) . The example below use RTSP/1.0 but
              HTTP/1.0 seems to be usable with no difference. <br>
            </font></font></p>
        <p class="msonormal" style="margin-top: 0.66cm; margin-bottom: 0.4cm" lang="en-US">
          <span style="display: inline-block; border-color: currentcolor currentcolor rgb(9, 89, 138); border-style: none none solid; border-width: medium medium 1pt; padding: 0cm 0cm 0.05cm; --darkreader-inline-border-top: currentcolor; --darkreader-inline-border-bottom: #0d80c6; --darkreader-inline-border-left: currentcolor; --darkreader-inline-border-right: currentcolor;" data-darkreader-inline-border-top="" data-darkreader-inline-border-bottom="" data-darkreader-inline-border-left="" data-darkreader-inline-border-right=""><font face="Segoe UI, sans-serif"><font style="font-size: 18pt" size="5"><b><font style="--darkreader-inline-color: #6fc2f6;" data-darkreader-inline-color="" color="#09598a">10.1. RTSP pairing (required only
                    once)</font></b></font></font></span></p>
        <p class="msonormal" style="margin-top: 0.26cm; margin-bottom: 0.5cm" lang="en-US">
          <font style="--darkreader-inline-color: #6fc2f6;" data-darkreader-inline-color="" color="#09598a"><font face="Segoe UI, sans-serif"><font style="font-size: 13pt" size="3"><b>START</b></font></font></font><font style="--darkreader-inline-color: #e8e6e3;" data-darkreader-inline-color="" color="#000000"><font face="Segoe UI, sans-serif"><font style="font-size: 12pt" size="3"><span lang="en-US"><br>
                </span></font></font></font></p>
        <p class="msonormal" style="margin-top: 0.26cm; margin-bottom: 0.5cm" lang="en-US"><font style="--darkreader-inline-color: #e8e6e3;" data-darkreader-inline-color="" color="#000000"><font face="Segoe UI, sans-serif"><font style="font-size: 12pt" size="3"><span lang="en-US">The </span></font></font></font><font style="--darkreader-inline-color: #e8e6e3;" data-darkreader-inline-color="" color="#000000"><font face="Segoe UI, sans-serif"><font style="font-size: 12pt" size="3"><span lang="en-US"><b>pair-pin-start </b></span></font></font></font><font style="--darkreader-inline-color: #e8e6e3;" data-darkreader-inline-color="" color="#000000"><font face="Segoe UI, sans-serif"><font style="font-size: 12pt" size="3"><span lang="en-US">POST reque</span></font></font></font><font style="--darkreader-inline-color: #e8e6e3;" data-darkreader-inline-color="" color="#000000"><font face="Segoe UI, sans-serif"><font style="font-size: 12pt" size="3"><span lang="en-US">st starts the procedure</span></font></font></font>
        </p>
        <p class="cli_srv" style="margin: 10px 10px 0px 30px; text-align: justify; background-color: rgb(255, 204, 204); border-color: rgb(170, 170, 170) rgb(170, 170, 170) currentcolor; border-style: dashed dashed none; border-width: 1px 1px medium; border-image: initial; padding: 5px; width: 650px; overflow: auto; font-size: 12.8px; font-variant: small-caps; font-weight: bold; color: rgb(0, 0, 0); font-family: &quot;Segoe UI&quot;, &quot;Lucida Grande&quot;, &quot;Trebuchet MS&quot;, Arial, &quot;lucida sans unicode&quot;, sans-serif; font-style: normal; letter-spacing: normal; text-indent: 0px; text-transform: none; white-space: normal; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial; --darkreader-inline-bgcolor: #520000; --darkreader-inline-border-top: #484e51; --darkreader-inline-border-right: #484e51; --darkreader-inline-border-left: #484e51; --darkreader-inline-border-bottom: currentcolor; --darkreader-inline-color: #e8e6e3;" data-darkreader-inline-bgcolor="" data-darkreader-inline-border-top="" data-darkreader-inline-border-right="" data-darkreader-inline-border-left="" data-darkreader-inline-border-bottom="" data-darkreader-inline-color="">client
          → server</p>
        <pre style="background-color: rgb(239, 248, 253); border-color: currentcolor rgb(170, 170, 170) rgb(170, 170, 170); border-style: none dashed dashed; border-width: medium 1px 1px; border-image: initial; padding: 5px; margin: 0px 10px 30px 30px; width: 650px; overflow: auto; font-weight: bold; color: rgb(0, 0, 0); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; text-align: start; text-indent: 0px; text-transform: none; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial; --darkreader-inline-bgcolor: #1d2021; --darkreader-inline-border-right: #484e51; --darkreader-inline-border-bottom: #484e51; --darkreader-inline-border-left: #484e51; --darkreader-inline-border-top: currentcolor; --darkreader-inline-color: #e8e6e3;" data-darkreader-inline-bgcolor="" data-darkreader-inline-border-right="" data-darkreader-inline-border-bottom="" data-darkreader-inline-border-left="" data-darkreader-inline-border-top="" data-darkreader-inline-color=""><code style="font-weight: bold;">POST /pair-pin-start RTSP/1.0
Connection: keep-alive<br></code></pre><p class="srv_cli" style="margin: 10px 10px 0px 30px; text-align: justify; background-color: rgb(204, 255, 204); border-color: rgb(170, 170, 170) rgb(170, 170, 170) currentcolor; border-style: dashed dashed none; border-width: 1px 1px medium; border-image: initial; padding: 5px; width: 650px; overflow: auto; font-size: 12.8px; font-variant: small-caps; font-weight: bold; color: rgb(0, 0, 0); font-family: &quot;Segoe UI&quot;, &quot;Lucida Grande&quot;, &quot;Trebuchet MS&quot;, Arial, &quot;lucida sans unicode&quot;, sans-serif; font-style: normal; letter-spacing: normal; text-indent: 0px; text-transform: none; white-space: normal; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial; --darkreader-inline-bgcolor: #145200; --darkreader-inline-border-top: #484e51; --darkreader-inline-border-right: #484e51; --darkreader-inline-border-left: #484e51; --darkreader-inline-border-bottom: currentcolor; --darkreader-inline-color: #e8e6e3;" data-darkreader-inline-bgcolor="" data-darkreader-inline-border-top="" data-darkreader-inline-border-right="" data-darkreader-inline-border-left="" data-darkreader-inline-border-bottom="" data-darkreader-inline-color="">server → client</p><pre style="background-color: rgb(239, 248, 253); border-color: currentcolor rgb(170, 170, 170) rgb(170, 170, 170); border-style: none dashed dashed; border-width: medium 1px 1px; border-image: initial; padding: 5px; margin: 0px 10px 30px 30px; width: 650px; overflow: auto; font-weight: bold; color: rgb(0, 0, 0); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; text-align: start; text-indent: 0px; text-transform: none; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial; --darkreader-inline-bgcolor: #1d2021; --darkreader-inline-border-right: #484e51; --darkreader-inline-border-bottom: #484e51; --darkreader-inline-border-left: #484e51; --darkreader-inline-border-top: currentcolor; --darkreader-inline-color: #e8e6e3;" data-darkreader-inline-bgcolor="" data-darkreader-inline-border-right="" data-darkreader-inline-border-bottom="" data-darkreader-inline-border-left="" data-darkreader-inline-border-top="" data-darkreader-inline-color=""><code style="font-weight: bold;">RTSP/1.0 200 OK
Server: AirTunes/320.20</code></pre><font style="--darkreader-inline-color: #6fc2f6;" data-darkreader-inline-color="" color="#09598a"><font face="Segoe UI, sans-serif"><font style="font-size: 13pt" size="3"><span lang="en-US"><b>STEP
                1 - CONFIRM PIN</b></span></font></font></font><font face="Segoe UI, sans-serif"><font style="font-size: 12pt" size="3"><br><br>The
          <b>pair-setup-pin </b>POST request is used to display a PIN code on
          the AppleTV.<br></font></font><font face="Segoe UI, sans-serif"><font style="font-size: 12pt" size="3"><br>Build
a
          <b>plist</b> :</font></font>

TAG | VALUE | SIZE | DESCRIPTION
-- | -- | -- | --
user | <unique id> | 16 | Up to 16 bytes unique ID to describe the device (e.g. MAC address)
method | pin | 3 | String 'pin' - AppleTV displays a 4 digit pin code

<font face="Segoe UI, sans-serif"><p class="msonormal" style="margin-top: 0.08cm; margin-bottom: 0.4cm" lang="en-US" align="justify">
      <font face="Segoe UI, sans-serif"><font style="font-size: 13pt" size="3">These
parameters
          do not seem to be used later in the protocol</font></font></p></font><p class="srv_cli" style="margin: 10px 10px 0px 30px; text-align: justify; background-color: rgb(204, 255, 204); border-color: rgb(170, 170, 170) rgb(170, 170, 170) currentcolor; border-style: dashed dashed none; border-width: 1px 1px medium; border-image: initial; padding: 5px; width: 650px; overflow: auto; font-size: 12.8px; font-variant: small-caps; font-weight: bold; color: rgb(0, 0, 0); font-family: &quot;Segoe UI&quot;, &quot;Lucida Grande&quot;, &quot;Trebuchet MS&quot;, Arial, &quot;lucida sans unicode&quot;, sans-serif; font-style: normal; letter-spacing: normal; text-indent: 0px; text-transform: none; white-space: normal; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial; --darkreader-inline-bgcolor: #145200; --darkreader-inline-border-top: #484e51; --darkreader-inline-border-right: #484e51; --darkreader-inline-border-left: #484e51; --darkreader-inline-border-bottom: currentcolor; --darkreader-inline-color: #e8e6e3;" data-darkreader-inline-bgcolor="" data-darkreader-inline-border-top="" data-darkreader-inline-border-right="" data-darkreader-inline-border-left="" data-darkreader-inline-border-bottom="" data-darkreader-inline-color="">server → client</p><pre style="background-color: rgb(239, 248, 253); border-color: currentcolor rgb(170, 170, 170) rgb(170, 170, 170); border-style: none dashed dashed; border-width: medium 1px 1px; border-image: initial; padding: 5px; margin: 0px 10px 30px 30px; width: 650px; overflow: auto; font-weight: bold; color: rgb(0, 0, 0); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; text-align: start; text-indent: 0px; text-transform: none; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial; --darkreader-inline-bgcolor: #1d2021; --darkreader-inline-border-right: #484e51; --darkreader-inline-border-bottom: #484e51; --darkreader-inline-border-left: #484e51; --darkreader-inline-border-top: currentcolor; --darkreader-inline-color: #e8e6e3;" data-darkreader-inline-bgcolor="" data-darkreader-inline-border-right="" data-darkreader-inline-border-bottom="" data-darkreader-inline-border-left="" data-darkreader-inline-border-top="" data-darkreader-inline-color=""><code style="font-weight: bold;">RTSP/1.0 200 OK
Content-Length: 116
Content-Type: application/x-apple-binary-plist
Server: AirTunes/320.20
bplist00.....SepkWauthTagO. K.@O...E.&amp;ED...Q<br></code></pre><font face="Segoe UI, sans-serif"><p class="msonormal" style="margin-top: 0.66cm; margin-bottom: 0.4cm" lang="en-US">
      <span style="display: inline-block; border-color: currentcolor currentcolor rgb(9, 89, 138); border-style: none none solid; border-width: medium medium 1pt; padding: 0cm 0cm 0.05cm; --darkreader-inline-border-top: currentcolor; --darkreader-inline-border-bottom: #0d80c6; --darkreader-inline-border-left: currentcolor; --darkreader-inline-border-right: currentcolor;" data-darkreader-inline-border-top="" data-darkreader-inline-border-bottom="" data-darkreader-inline-border-left="" data-darkreader-inline-border-right=""><font face="Segoe UI, sans-serif"><font style="font-size: 18pt" size="5"><b><font style="--darkreader-inline-color: #6fc2f6;" data-darkreader-inline-color="" color="#09598a">10.2.
                RTSP session authentication</font></b></font></font></span></p>
    <p class="msonormal" style="margin-top: 0.08cm; margin-bottom: 0.4cm" lang="en-US" align="justify">
      <font face="Segoe UI, sans-serif"><font style="font-size: 12pt" size="3">Now,
before
          initialing any audio, video or exchange with the AppleTV, each
          RTSP session must be authenticated. This means that after a TEARDOWN,
          the same protocol must happen again (only the authentication, not the
          pairing). The <b>auth_secret</b> &lt;a&gt; will now be used</font></font></p>
    <p class="msonormal" style="margin-top: 0.08cm; margin-bottom: 0.4cm" lang="en-US" align="justify">
      <font style="--darkreader-inline-color: #6fc2f6;" data-darkreader-inline-color="" color="#09598a"><font face="Segoe UI, sans-serif"><font style="font-size: 13pt" size="3"><b>STEP
              1 – CREATE NEW KEYS</b></font></font></font></p>
    <p class="msonormal" style="margin-top: 0.08cm; margin-bottom: 0.4cm" align="justify">
      <font style="--darkreader-inline-color: #e8e6e3;" data-darkreader-inline-color="" color="#000000"><font face="Segoe UI, sans-serif"><font style="font-size: 12pt" size="3"><span lang="en-US">Generate
              locally a random 32 bytes number and use a Curve25519 </span></font></font></font><a href="https://en.wikipedia.org/wiki/Elliptic_curve_Diffie%E2%80%93Hellman"><font style="--darkreader-inline-color: #e8e6e3;" data-darkreader-inline-color="" color="#000000"><span style="text-decoration: none"><font face="Segoe UI, sans-serif"><font style="font-size: 12pt" size="3"><span lang="en-US">elliptic
                  curve Diffie–Hellman</span></font></font></span></font></a><font style="--darkreader-inline-color: #e8e6e3;" data-darkreader-inline-color="" color="#000000"><font face="Segoe UI, sans-serif"><font style="font-size: 12pt" size="3"><span lang="en-US"> (ECDH)
              algorithm to build a verifier key pair &lt;v_pub&gt; and
              &lt;v_priv&gt;
              (32 bytes each). </span></font></font></font>
    </p>
    <p class="msonormal" style="margin-top: 0.08cm; margin-bottom: 0.4cm" lang="en-US" align="justify">
      <font face="Segoe UI, sans-serif"><font style="font-size: 12pt" size="3">As
above,
          retrieve the public key &lt;a_pub&gt; from the <b>auth_secret</b>
          &lt;a&gt; using Ed25519 (Edwards-curve Digital Signature
          Algorithm - EdDSA)</font></font></p>
    <p class="msonormal" style="margin-top: 0.08cm; margin-bottom: 0.4cm" lang="en-US" align="justify">
      <font face="Segoe UI, sans-serif"><font style="font-size: 13pt" size="3"><font style="font-size: 12pt" size="3">Concatenate
            &lt;v_pub&gt; and &lt;a_pub&gt;, lead by a 4 bytes header</font>
          <font style="font-size: 12pt" size="3">“\0x01\0x00\0x00\0x00” and
            send this in the body of an HTTP POST request (68 bytes): <br></font></font></font></p><p class="msonormal" style="margin-top: 0.08cm; margin-bottom: 0.4cm" lang="en-US" align="justify"><span style="display: inline-block; border: medium none; padding: 0cm; --darkreader-inline-border-top: currentcolor; --darkreader-inline-border-right: currentcolor; --darkreader-inline-border-bottom: currentcolor; --darkreader-inline-border-left: currentcolor;" data-darkreader-inline-border-top="" data-darkreader-inline-border-right="" data-darkreader-inline-border-bottom="" data-darkreader-inline-border-left=""><font style="font-size: 10pt" size="2"><span style="background: transparent; --darkreader-inline-bgcolor: transparent; --darkreader-inline-bgimage: none;" data-darkreader-inline-bgcolor="" data-darkreader-inline-bgimage=""><font face="Courier New">    body =     “\0x01\0x00\0x00\0x00”&lt;v_pub&gt;&lt;a_pub&gt; </font></span></font></span></p><p class="msonormal" style="margin-top: 0.08cm; margin-bottom: 0.4cm" lang="en-US" align="justify"><font style="--darkreader-inline-color: #e8e6e3;" data-darkreader-inline-color="" color="#000000"><font face="Segoe UI, sans-serif"><font style="font-size: 12pt" size="3"><span lang="en-US">This is NOT a </span></font></font></font><font style="--darkreader-inline-color: #e8e6e3;" data-darkreader-inline-color="" color="#000000"><font face="Segoe UI, sans-serif"><font style="font-size: 12pt" size="3"><span lang="en-US"><b>plist</b></span></font></font></font>
    
    </p></font><p class="cli_srv" style="margin: 10px 10px 0px 30px; text-align: justify; background-color: rgb(255, 204, 204); border-color: rgb(170, 170, 170) rgb(170, 170, 170) currentcolor; border-style: dashed dashed none; border-width: 1px 1px medium; border-image: initial; padding: 5px; width: 650px; overflow: auto; font-size: 12.8px; font-variant: small-caps; font-weight: bold; color: rgb(0, 0, 0); font-family: &quot;Segoe UI&quot;, &quot;Lucida Grande&quot;, &quot;Trebuchet MS&quot;, Arial, &quot;lucida sans unicode&quot;, sans-serif; font-style: normal; letter-spacing: normal; text-indent: 0px; text-transform: none; white-space: normal; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial; --darkreader-inline-bgcolor: #520000; --darkreader-inline-border-top: #484e51; --darkreader-inline-border-right: #484e51; --darkreader-inline-border-left: #484e51; --darkreader-inline-border-bottom: currentcolor; --darkreader-inline-color: #e8e6e3;" data-darkreader-inline-bgcolor="" data-darkreader-inline-border-top="" data-darkreader-inline-border-right="" data-darkreader-inline-border-left="" data-darkreader-inline-border-bottom="" data-darkreader-inline-color="">client
      → server</p>
    <pre style="background-color: rgb(239, 248, 253); border-color: currentcolor rgb(170, 170, 170) rgb(170, 170, 170); border-style: none dashed dashed; border-width: medium 1px 1px; border-image: initial; padding: 5px; margin: 0px 10px 30px 30px; width: 650px; overflow: auto; font-weight: bold; color: rgb(0, 0, 0); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; text-align: start; text-indent: 0px; text-transform: none; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial; --darkreader-inline-bgcolor: #1d2021; --darkreader-inline-border-right: #484e51; --darkreader-inline-border-bottom: #484e51; --darkreader-inline-border-left: #484e51; --darkreader-inline-border-top: currentcolor; --darkreader-inline-color: #e8e6e3;" data-darkreader-inline-bgcolor="" data-darkreader-inline-border-right="" data-darkreader-inline-border-bottom="" data-darkreader-inline-border-left="" data-darkreader-inline-border-top="" data-darkreader-inline-color=""><code style="font-weight: bold;">POST /pair-verify RTSP/1.0
Content-Type: application/octet-stream
Content-Length: 68
....\5...4...Q..J..C...b.CiT@R....s.&gt;+..qQ.. .&gt;+..qQ..<br></code></pre><font face="Segoe UI, sans-serif"><p class="msonormal" style="margin-top: 0.08cm; margin-bottom: 0.4cm" lang="en-US" align="justify">
      <font face="Segoe UI, sans-serif"><font style="font-size: 12pt" size="3">The
AppleTV
          responds with a body containing 96 bytes of data. Again, this is NOT
          a <b>plist</b>, but just plain binary. The first 32 bytes are an AppleTV
          public key &lt;atv_pub&gt; and the remaining bytes (usually 64) are
          some data &lt;atv_data&gt; to be used in next step.</font></font></p></font><p class="srv_cli" style="margin: 10px 10px 0px 30px; text-align: justify; background-color: rgb(204, 255, 204); border-color: rgb(170, 170, 170) rgb(170, 170, 170) currentcolor; border-style: dashed dashed none; border-width: 1px 1px medium; border-image: initial; padding: 5px; width: 650px; overflow: auto; font-size: 12.8px; font-variant: small-caps; font-weight: bold; color: rgb(0, 0, 0); font-family: &quot;Segoe UI&quot;, &quot;Lucida Grande&quot;, &quot;Trebuchet MS&quot;, Arial, &quot;lucida sans unicode&quot;, sans-serif; font-style: normal; letter-spacing: normal; text-indent: 0px; text-transform: none; white-space: normal; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial; --darkreader-inline-bgcolor: #145200; --darkreader-inline-border-top: #484e51; --darkreader-inline-border-right: #484e51; --darkreader-inline-border-left: #484e51; --darkreader-inline-border-bottom: currentcolor; --darkreader-inline-color: #e8e6e3;" data-darkreader-inline-bgcolor="" data-darkreader-inline-border-top="" data-darkreader-inline-border-right="" data-darkreader-inline-border-left="" data-darkreader-inline-border-bottom="" data-darkreader-inline-color="">server → client</p><pre style="background-color: rgb(239, 248, 253); border-color: currentcolor rgb(170, 170, 170) rgb(170, 170, 170); border-style: none dashed dashed; border-width: medium 1px 1px; border-image: initial; padding: 5px; margin: 0px 10px 30px 30px; width: 650px; overflow: auto; font-weight: bold; color: rgb(0, 0, 0); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; text-align: start; text-indent: 0px; text-transform: none; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial; --darkreader-inline-bgcolor: #1d2021; --darkreader-inline-border-right: #484e51; --darkreader-inline-border-bottom: #484e51; --darkreader-inline-border-left: #484e51; --darkreader-inline-border-top: currentcolor; --darkreader-inline-color: #e8e6e3;" data-darkreader-inline-bgcolor="" data-darkreader-inline-border-right="" data-darkreader-inline-border-bottom="" data-darkreader-inline-border-left="" data-darkreader-inline-border-top="" data-darkreader-inline-color=""><code style="font-weight: bold;">RTSP/1.0 200 OK
Content-Length: 96
Content-Type: application/octet-stream
Server: AirTunes/320.20.1
.............9...%....bN.KL9$k....N.........k.)...kI-..s_T...r.......Y.......9.41..h6..g....-..</code></pre><font face="Segoe UI, sans-serif"><p class="msonormal" style="margin-top: 0.08cm; margin-bottom: 0.4cm" lang="en-US" align="justify"><font style="--darkreader-inline-color: #6fc2f6;" data-darkreader-inline-color="" color="#09598a"><font face="Segoe UI, sans-serif"><font style="font-size: 13pt" size="3"><b>STEP
              2 - AES</b></font></font></font></p></font><font face="Segoe UI, sans-serif">
    <p class="msonormal" style="margin-top: 0.08cm; margin-bottom: 0.4cm" lang="en-US" align="justify">
      <font face="Segoe UI, sans-serif"><font style="font-size: 12pt" size="3">This
last
          step is to finalize the verification. It requires Ed25519,
          Curve25519, a sha512 digest, and an AES encryption in CTR (Counter)
          mode. This provides an encrypted message that will be sent in an
          HTTP/RTSP body</font></font></p></font><ol type="1"><font face="Segoe UI, sans-serif"><font size="3"><font face="Segoe UI, sans-serif"><font style="font-size: 12pt" size="3"><li><font face="Segoe UI, sans-serif"><font size="3"><font face="Segoe UI, sans-serif"><font style="font-size: 12pt" size="3">Create a shared secret &lt;shared&gt; between &lt;v_priv&gt; and &lt;atv_pub&gt;, using Curve25519 algorithm</font></font></font></font></li><li><font face="Segoe UI, sans-serif"><font size="3"><font face="Segoe UI, sans-serif"><font style="font-size: 12pt" size="3">Use
 Ed25519 signature algorithm to sign the concatenation of &lt;v_pub&gt; 
and &lt;atv_pub&gt; (in that order), using the keypair &lt;a_pub&gt; and
 &lt;a&gt;. Call the result &lt;signed&gt;</font></font></font></font></li><li>Create the AES key with the first 16 bytes of a sha512 digest made with<br><ul><li>The string “Pair-Verify-AES-Key” (in UTF-8)</li><li>The shared secret &lt;shared&gt; created on using Curve25519</li></ul></li>
    		<li>Create the AES IV with the first 16 bytes of a sha512 digest made with<ul><li>The string “Pair-Verify-AES-IV” (in UTF-8)</li><li>The shared secret &lt;shared&gt; created on using Curve25519</li></ul></li>
  <li><font face="Segoe UI, sans-serif"><font style="font-size: 12pt" size="3">Use
 this AES key and IV to build a signature by encoding 
&lt;atv_data&gt; and &lt;signed&gt;. Encrypt &lt;atv_data&gt; first, 
discard the result and then encrypt &lt;signed&gt;. Although the first 
encrypted data is discarded, this is important due to the counter 
feature of AES CTR<ul><li>Encrypt &lt;atv_data&gt;, discard result</li><li>Encrypt &lt;signed&gt; and keep result as the signature &lt;signature&gt; (64 bytes)</li></ul></font></font></li><li>Concatenate
 this &lt;signature&gt; with a 4 bytes header “\0x00\0x00\0x00\0x00” and
 send this in the body of an HTTP POST request (68 bytes):</li></font></font></font></font>
</ol><font face="Segoe UI, sans-serif">
    </font><p class="cli_srv" style="margin: 10px 10px 0px 30px; text-align: justify; background-color: rgb(255, 204, 204); border-color: rgb(170, 170, 170) rgb(170, 170, 170) currentcolor; border-style: dashed dashed none; border-width: 1px 1px medium; border-image: initial; padding: 5px; width: 650px; overflow: auto; font-size: 12.8px; font-variant: small-caps; font-weight: bold; color: rgb(0, 0, 0); font-family: &quot;Segoe UI&quot;, &quot;Lucida Grande&quot;, &quot;Trebuchet MS&quot;, Arial, &quot;lucida sans unicode&quot;, sans-serif; font-style: normal; letter-spacing: normal; text-indent: 0px; text-transform: none; white-space: normal; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial; --darkreader-inline-bgcolor: #520000; --darkreader-inline-border-top: #484e51; --darkreader-inline-border-right: #484e51; --darkreader-inline-border-left: #484e51; --darkreader-inline-border-bottom: currentcolor; --darkreader-inline-color: #e8e6e3;" data-darkreader-inline-bgcolor="" data-darkreader-inline-border-top="" data-darkreader-inline-border-right="" data-darkreader-inline-border-left="" data-darkreader-inline-border-bottom="" data-darkreader-inline-color="">client
      → server</p>
    
<pre style="background-color: rgb(239, 248, 253); border-color: currentcolor rgb(170, 170, 170) rgb(170, 170, 170); border-style: none dashed dashed; border-width: medium 1px 1px; border-image: initial; padding: 5px; margin: 0px 10px 30px 30px; width: 650px; overflow: auto; font-weight: bold; color: rgb(0, 0, 0); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; text-align: start; text-indent: 0px; text-transform: none; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial; --darkreader-inline-bgcolor: #1d2021; --darkreader-inline-border-right: #484e51; --darkreader-inline-border-bottom: #484e51; --darkreader-inline-border-left: #484e51; --darkreader-inline-border-top: currentcolor; --darkreader-inline-color: #e8e6e3;" data-darkreader-inline-bgcolor="" data-darkreader-inline-border-right="" data-darkreader-inline-border-bottom="" data-darkreader-inline-border-left="" data-darkreader-inline-border-top="" data-darkreader-inline-color=""><code style="font-weight: bold;">POST /pair-verify RTSP/1.0
Content-Type: application/octet-stream
Content-Length: 68
....F.ATu.:.{..............X......."D2.C!....R;.P~....-....4.ZT......</code></pre><font face="Segoe UI, sans-serif"><p class="msonormal" style="margin-top: 0.08cm; margin-bottom: 0.4cm" lang="en-US" align="justify">
      <font face="Segoe UI, sans-serif"><font style="font-size: 12pt" size="3">The
AppleTV
          should respond with an HTTP/RTSP 200 and the session (socket)
          is valid</font></font></p>
    </font><p class="srv_cli" style="margin: 10px 10px 0px 30px; text-align: justify; background-color: rgb(204, 255, 204); border-color: rgb(170, 170, 170) rgb(170, 170, 170) currentcolor; border-style: dashed dashed none; border-width: 1px 1px medium; border-image: initial; padding: 5px; width: 650px; overflow: auto; font-size: 12.8px; font-variant: small-caps; font-weight: bold; color: rgb(0, 0, 0); font-family: &quot;Segoe UI&quot;, &quot;Lucida Grande&quot;, &quot;Trebuchet MS&quot;, Arial, &quot;lucida sans unicode&quot;, sans-serif; font-style: normal; letter-spacing: normal; text-indent: 0px; text-transform: none; white-space: normal; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial; --darkreader-inline-bgcolor: #145200; --darkreader-inline-border-top: #484e51; --darkreader-inline-border-right: #484e51; --darkreader-inline-border-left: #484e51; --darkreader-inline-border-bottom: currentcolor; --darkreader-inline-color: #e8e6e3;" data-darkreader-inline-bgcolor="" data-darkreader-inline-border-top="" data-darkreader-inline-border-right="" data-darkreader-inline-border-left="" data-darkreader-inline-border-bottom="" data-darkreader-inline-color="">server → client</p>
<pre style="background-color: rgb(239, 248, 253); border-color: currentcolor rgb(170, 170, 170) rgb(170, 170, 170); border-style: none dashed dashed; border-width: medium 1px 1px; border-image: initial; padding: 5px; margin: 0px 10px 30px 30px; width: 650px; overflow: auto; font-weight: bold; color: rgb(0, 0, 0); font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; text-align: start; text-indent: 0px; text-transform: none; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-style: initial; text-decoration-color: initial; --darkreader-inline-bgcolor: #1d2021; --darkreader-inline-border-right: #484e51; --darkreader-inline-border-bottom: #484e51; --darkreader-inline-border-left: #484e51; --darkreader-inline-border-top: currentcolor; --darkreader-inline-color: #e8e6e3;" data-darkreader-inline-bgcolor="" data-darkreader-inline-border-right="" data-darkreader-inline-border-bottom="" data-darkreader-inline-border-left="" data-darkreader-inline-border-top="" data-darkreader-inline-color=""><code style="font-weight: bold;">RTSP/1.0 200 OK
Content-Length: 0
Content-Type: application/octet-stream
Server: AirTunes/320.20.1</code></pre><font face="Segoe UI, sans-serif"><p class="msonormal" style="margin-top: 0.66cm; margin-bottom: 0.4cm" lang="en-US">
      <span style="display: inline-block; border-color: currentcolor currentcolor rgb(9, 89, 138); border-style: none none solid; border-width: medium medium 1pt; padding: 0cm 0cm 0.05cm; --darkreader-inline-border-top: currentcolor; --darkreader-inline-border-bottom: #0d80c6; --darkreader-inline-border-left: currentcolor; --darkreader-inline-border-right: currentcolor;" data-darkreader-inline-border-top="" data-darkreader-inline-border-bottom="" data-darkreader-inline-border-left="" data-darkreader-inline-border-right=""><font face="Segoe UI, sans-serif"><font style="font-size: 18pt" size="5"><b><font style="--darkreader-inline-color: #6fc2f6;" data-darkreader-inline-color="" color="#09598a">10.3.
                Test vector</font></b></font></font></span></p>
    <p class="msonormal" style="margin-bottom: 0.26cm" lang="en-US" align="justify">
      <font face="Segoe UI, sans-serif"><font style="font-size: 12pt" size="3">As
this
          is an awful lot of cryptography where everything can and will go
          wrong, so here is a test vector to verify that you do step by step</font></font></p><p class="msonormal" style="margin-bottom: 0.26cm" lang="en-US" align="justify"><font face="Segoe UI, sans-serif"><font style="font-size: 10pt" size="3"><code>PAIRING<br></code></font></font></p><p class="msonormal" style="margin-bottom: 0.26cm" lang="en-US" align="justify"><font face="Segoe UI, sans-serif"><font style="font-size: 10pt" size="3"><code>&lt;ID&gt;    :366B4165DD64AD3A (as a string, not an HEX value)<br>
        
&lt;pk&gt;    :4223ddb35967419ddfece40d6b552b797140129c1c262da1b83d413a7f9674aff834171336dabadf9faa95962331e44838d5f66c46649d583ee44827755651215dcd5881056f7fd7d6445b844ccc5793cc3bbd5887029a5abef8b173a3ad8f81326435e9d49818275734ef483b2541f4e2b99b838164ad5fe4a7cae40599fa41bd0e72cb5495bdd5189805da44b7df9b7ed29af326bb526725c2b1f4115f9d91e41638876eeb1db26ef6aed5373f72e3907cc72997ee9132a0dcafda24115730c9db904acbed6d81dc4b02200a5f5281bf321d5a3216a709191ce6ad36d383e79be76e37a2ed7082007c51717e099e7bedd7387c3f82a916d6aca2eb2b6ff3f3<br>
        &lt;salt&gt;  :d62c98fe76c77ad445828c33063fc36f<br>
        
&lt;A&gt;     :47662731cbe1ba0b130dc5e65320dc2a4b60371e086212a7a55ed4a3653b2d1e861569309c97b4f88433564bd47f6de13ecc440db26998478b266eaa8195a81c28f89a989bc538c477be302fd96bb3fa809e9a94b0aac28d6a00aa057892ba26b2b2cad4d8ec6a9e4207754926c985c393feb6e8b7fb82bd8043709866d7b53a592a940d8e44a7d08fbbda51bf5c9091c251988236147364cb75ad5a4efbeed242fd78496f0cda365965255c8214bd264c259fa2f2a8bfec70eecb32d2ded4c5c35e5e802a22bf58f7cd629fb2f3b4a2498b95f63eab37be9fb0f75c3fcbea8c083d0311302ebc2c3bc0a0525ba5bf3fcffe5b5668b4905a8e6cdb70d89f4b1b<br>&lt;a&gt;     :a18b940d3e1302e932a64defccf560a0714b3fa2683bbe3cea808b3abfa58b7d<br>&lt;a_pub&gt; :0ceaa63dedd87d2da05ff0bdfbd99b5734911269c70664b9a74e04ae5cdbeca7<br>&lt;M1&gt;    :4b4e638bf08526e4229fd079675fedfd329b97ef<br>&lt;K&gt;     :9a689113a76b44583e73f9662eb172e830886ed988f04c6c0030f0e93c68784de27dbf30c5d151fb<br>&lt;pin&gt;   :1234 (as a string)<br>&lt;aes_key&gt;   :a043357cee40a9ae0731dd50859cccfb<br>&lt;aes_iv&gt;    :da36ea69a94d51d881086e9080dbaef8<br>&lt;epk&gt;       :5de0f61622b0d41bc098b07f229863f49e1a1c1030908b0ec620386e089a20c4<br>&lt;tag&gt;       :3b13d2e85f00555c6a05df5cb03a2105</code></font></font></p><p class="msonormal" style="margin-bottom: 0.26cm" lang="en-US" align="justify"><font face="Segoe UI, sans-serif"><font style="font-size: 10pt" size="3"><code>VERIFYING<br></code></font></font></p><p class="msonormal" style="margin-top: 0.66cm; margin-bottom: 0.4cm" lang="en-US"><font face="Segoe UI, sans-serif"><font style="font-size: 10pt" size="3"><code>&lt;v_pub&gt;     :f5078944f29ec2bc3ffe5b04e17772b884ce6d1f88e255582e8b35dda8fa7f35<br>
        &lt;atv_pub&gt;   :d62c8c9548d836736978ad4d426df3495192407bbbb9466c9970794cdd2fe43a<br>
        
&lt;atv_data&gt;  :3067a3ea868ade5c9fab43a8d5dc4d53ca1115dbf1c882888f877e85b65c3a82a61583f24c33bf0b9a6ec5c4ab2ecc555a939e7633557453854795e82f2d7ef6<br>&lt;shared&gt;    :b7085ca45bd640d966525cbdbc0745bd1d80aa6e6ee48270b60affba3cccac31<br>
        &lt;aes_key&gt;   :2556d9ef1780c8283eecf259fc7207af<br>&lt;aes_iv&gt;    :453404da307f780e6d50e52d7dc62325<br>
        
&lt;signed&gt;    :82a0cf6cdba66df407fdeb51ac3884748e3a47c8de3f681d534299e707428ce19f6822d2bf925c5d197f1042e7c5b7160a764e42f9fbe33ce57b3704821cff0d<br>&lt;signature&gt; :89dfefdc253147f32f5dc00e4a7042ebccdec663a422c80c1dd5ab69e9cc3304be2de1b0620cdef4749ccdffb4a8f4c4f704124e00f07b6efc3a722f173418a5</code></font></font></p><p class="msonormal" style="margin-top: 0.66cm; margin-bottom: 0.4cm" lang="en-US"><span style="display: inline-block; border-color: currentcolor currentcolor rgb(9, 89, 138); border-style: none none solid; border-width: medium medium 1pt; padding: 0cm 0cm 0.05cm; --darkreader-inline-border-top: currentcolor; --darkreader-inline-border-bottom: #0d80c6; --darkreader-inline-border-left: currentcolor; --darkreader-inline-border-right: currentcolor;" data-darkreader-inline-border-top="" data-darkreader-inline-border-bottom="" data-darkreader-inline-border-left="" data-darkreader-inline-border-right=""><font face="Segoe UI, sans-serif"><font style="font-size: 18pt" size="5"><b><font style="--darkreader-inline-color: #6fc2f6;" data-darkreader-inline-color="" color="#09598a">10.4.
                Perl code example</font></b></font></font></span></p><p class="MsoNormal" style="margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal"><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black; --darkreader-inline-color: #e8e6e3;" data-darkreader-inline-color="" lang="EN-US">
        </span></p><xmp>
use strict;
use strict;

use File::Spec::Functions;
use Data::Dumper;
use LWP::Simple;
use LWP;
use Data::Plist::BinaryWriter;
use Data::Plist::BinaryReader;
use feature qw(say);
use Crypt::SRP;
use Math::BigInt;
use Crypt::Digest::SHA512 qw (sha512);
use Crypt::AuthEnc::GCM qw(gcm_encrypt_authenticate gcm_decrypt_verify);
use Crypt::Ed25519;
use Crypt::Curve25519;
use Crypt::Mode::CTR;
use Encode qw(decode encode);

my $force  = 0;
my $host = 'http://192.168.1.10:7000';

sub step {
	my ($ua, $url, $param) = @_;
	my $req = HTTP::Request-&amp;gt;new(POST =&amp;gt; $url);
	
	return if $force;
	
	$req-&amp;gt;header('Content-Type' =&amp;gt; 'application/x-apple-binary-plist');
	# there was something strange with UA when set to itunes 12.x.y but can't remember what
	# $req-&amp;gt;header('User-Agent' =&amp;gt; 'iTunes/4.7.1 (Windows; N; Windows 7; 8664; EN; cp1252) SqueezeCenter, Squeezebox Server, Logitech Media Server');
	
	if (defined $param) {
		my $bplist = Data::Plist::BinaryWriter-&amp;gt;new;
		$req-&amp;gt;content($bplist-&amp;gt;write($param));			 
	}	
	
	my $res = $ua-&amp;gt;request($req);
	#say Dumper($res);
	return undef if !$res-&amp;gt;content;
	
	my $bplist = Data::Plist::BinaryReader-&amp;gt;new;
	my $data = $bplist-&amp;gt;open_string($res-&amp;gt;content)-&amp;gt;data;	
	#say Dumper($data);
	
	return $data;
}

my $client_id = uc(unpack('H*', Crypt::PRNG::random_bytes(8)));
$client_id = '366B4165DD64AD3A' if ($force);
say ("&amp;lt;ID&amp;gt;    :", $client_id);

my $data;
my $param;
my $ua = LWP::UserAgent-&amp;gt;new(keep_alive =&amp;gt; 1);
$ua-&amp;gt;timeout(2);

# step 0)
say "step ... 0";
step($ua, '$host/pair-pin-start');

# step 1)
say "step ... 1";
$param = { 'method' =&amp;gt; 'pin', 'user' =&amp;gt; $client_id};
$data = step($ua, '$host/pair-setup-pin', $param);

# step 2)
say "step ... 2";
my $client = Crypt::SRP-&amp;gt;new('RFC5054-2048bit', 'SHA1');
my $pin;

if ($force) {
	$data-&amp;gt;{pk} = Crypt::SRP::_bignum2bytes(Math::BigInt-&amp;gt;new('0x4223ddb35967419ddfece40d6b552b797140129c1c262da1b83d413a7f9674aff834171336dabadf9faa95962331e44838d5f66c46649d583ee44827755651215dcd5881056f7fd7d6445b844ccc5793cc3bbd5887029a5abef8b173a3ad8f81326435e9d49818275734ef483b2541f4e2b99b838164ad5fe4a7cae40599fa41bd0e72cb5495bdd5189805da44b7df9b7ed29af326bb526725c2b1f4115f9d91e41638876eeb1db26ef6aed5373f72e3907cc72997ee9132a0dcafda24115730c9db904acbed6d81dc4b02200a5f5281bf321d5a3216a709191ce6ad36d383e79be76e37a2ed7082007c51717e099e7bedd7387c3f82a916d6aca2eb2b6ff3f3'));
	$data-&amp;gt;{salt} = Crypt::SRP::_bignum2bytes(Math::BigInt-&amp;gt;new('0xd62c98fe76c77ad445828c33063fc36f'));
	$client-&amp;gt;{predefined_a} = Math::BigInt-&amp;gt;new('0xa18b940d3e1302e932a64defccf560a0714b3fa2683bbe3cea808b3abfa58b7d');
	$pin = '1234';
} 

my ($A, $a) = $client-&amp;gt;client_compute_A(32);
my $a_public = Crypt::Ed25519::eddsa_public_key($a);
say "&amp;lt;pk&amp;gt;    :", unpack("H*", $data-&amp;gt;{pk});
say "&amp;lt;salt&amp;gt;  :", unpack("H*", $data-&amp;gt;{salt});
say "&amp;lt;A&amp;gt;     :", unpack("H*", $A);
say "&amp;lt;a&amp;gt;     :", unpack("H*", $a);
say "&amp;lt;a_pub&amp;gt; :", unpack("H*", $a_public);
exit if !$client-&amp;gt;client_verify_B($data-&amp;gt;{pk});

if (!$force) {
	print "enter PIN: ";
	$pin = &amp;lt;STDIN&amp;gt;;
	chomp($pin);
}	

$client-&amp;gt;client_init($client_id, $pin, $data-&amp;gt;{salt});
my $M1 = $client-&amp;gt;client_compute_M1;
say "&amp;lt;M1&amp;gt;    :", unpack("H*", $M1);

$param = { 'pk' =&amp;gt; $A, 'proof' =&amp;gt; $M1 };
$data = step($ua, '$host/pair-setup-pin', $param);

#exit if !$client-&amp;gt;client_verify_M2($data-&amp;gt;{proof});
my $K = $client-&amp;gt;get_secret_K;
say "&amp;lt;K&amp;gt;     :", unpack("H*", $K);

# step 3)
say "step ... 3";
my $sha = Crypt::Digest::SHA512-&amp;gt;new;

$sha-&amp;gt;add( encode('UTF-8','Pair-Setup-AES-Key') );
$sha-&amp;gt;add( $K );
my $aes_key = substr($sha-&amp;gt;digest, 0, 16);
say "&amp;lt;aes_key&amp;gt;     :", unpack("H*", $aes_key);

$sha-&amp;gt;reset;
$sha-&amp;gt;add( encode('UTF-8','Pair-Setup-AES-IV') );
$sha-&amp;gt;add( $K );
my $aes_iv = substr($sha-&amp;gt;digest, 0, 16);
substr($aes_iv, -1, 1) = pack('C', unpack('C', substr($aes_iv, -1, 1)) + 1);
say "&amp;lt;aes_iv&amp;gt;      :", unpack("H*", $aes_iv);

my ($epk, $tag) = gcm_encrypt_authenticate('AES', $aes_key, $aes_iv, '', $a_public);
say "&amp;lt;epk&amp;gt;         :", unpack("H*", $epk);
say "&amp;lt;tag&amp;gt;         :", unpack("H*", $tag);

$param = { 'epk' =&amp;gt; $epk, 'authTag' =&amp;gt; $tag };
$data = step($ua, '$host/pair-setup-pin', $param);

if (defined $data) {
	say "SUCCESS";
} else {
	say "FAILED";	
}

my $credentials = $client_id . ":" . unpack("H*", $a);
say "credentials   :", $credentials;

# ============================= VERIFICATION ===================================

# verification 1)
my ($client_id, $a) = split(/:/, $credentials);
$a = pack("H*", $a);
my $a_public = Crypt::Ed25519::eddsa_public_key($a);
say "a_pub         :", unpack("H*", $a_public);

say "verify ... 1";
my $verifier = Crypt::Curve25519-&amp;gt;new();
my $verify_secret_hex;
if ($force) {
	$verify_secret_hex = $verifier-&amp;gt;secret_key( unpack('H*', $a ) );
} else {
	$verify_secret_hex = $verifier-&amp;gt;secret_key( unpack('H*', Crypt::PRNG::random_bytes(32)) );
}

my $verify_public = pack("H*", $verifier-&amp;gt;public_key( $verify_secret_hex ));
say "verify_pub    :", unpack("H*", $verify_public);

my $req = HTTP::Request-&amp;gt;new(POST =&amp;gt; '$host/pair-verify');
$req-&amp;gt;header('Content-Type' =&amp;gt; 'application/octet-stream');
$req-&amp;gt;content("\x01\x00\x00\x00" . $verify_public . $a_public );			 
my $res = $ua-&amp;gt;request($req);
#say Dumper($res);

$data = $res-&amp;gt;content;
if ($force) {
	$data = pack("H*", 'd62c8c9548d836736978ad4d426df3495192407bbbb9466c9970794cdd2fe43a3067a3ea868ade5c9fab43a8d5dc4d53ca1115dbf1c882888f877e85b65c3a82a61583f24c33bf0b9a6ec5c4ab2ecc555a939e7633557453854795e82f2d7ef6');
}	

my $atv_public = substr($data, 0, 32);
my $atv_data = substr($data, 32);
say "atv_public    :", unpack("H*", $atv_public);
say "atv_data      :", unpack("H*", $atv_data);

# verification 2)
say "verify ... 2";

my $shared_secret = pack("H*", $verifier-&amp;gt;shared_secret( $verify_secret_hex, unpack("H*", $atv_public)));
say "shared_secret :", unpack("H*", $shared_secret);

my $sha = Crypt::Digest::SHA512-&amp;gt;new;

$sha-&amp;gt;add( encode('UTF-8','Pair-Verify-AES-Key') );
$sha-&amp;gt;add( $shared_secret );
my $aes_key = substr($sha-&amp;gt;digest, 0, 16);
say "aes_key       :", unpack("H*", $aes_key);

$sha-&amp;gt;reset;
$sha-&amp;gt;add( encode('UTF-8','Pair-Verify-AES-IV') );
$sha-&amp;gt;add( $shared_secret );
my $aes_iv = substr($sha-&amp;gt;digest, 0, 16);
say "aes_iv        :", unpack("H*", $aes_iv);

my $signed = Crypt::Ed25519::eddsa_sign($verify_public . $atv_public, $a_public, $a);
#say "buf: ", unpack("H*", $verify_public . $atv_public);
say "signed        :", unpack("H*", $signed);

my $m = Crypt::Mode::CTR-&amp;gt;new('AES', 1);
$m-&amp;gt;start_encrypt($aes_key, $aes_iv);
$m-&amp;gt;add($atv_data);
my $signature = $m-&amp;gt;add($signed);
$signature = "\x00\x00\x00\x00" . $signature; 
say "signature     :", unpack("H*", $signature);

my $req = HTTP::Request-&amp;gt;new(POST =&amp;gt; '$host/pair-verify');
$req-&amp;gt;header('Content-Type' =&amp;gt; 'application/octet-stream');
$req-&amp;gt;content($signature);			 
my $res = $ua-&amp;gt;request($req);

if ($res-&amp;gt;is_success) {
	say "VERIFIED";
} else {
	say "FAILED";	
}	
			 </xmp>
         </font><!--EndFragment-->
</body>
</html>Version 0.12
10. Pairing & Authenticating

Starting with iOS 10.2, AppleTV has forced device authentication. First, the AppleTV must register (pair) the device (only once) and then pairing must be verified at every RTSP connection. Most data are exchanged using Apple’s binary plist format.

It’s critical that the whole exchange (maybe except the /pair-pin-start) is done with the same socket, so make sure your HTTP library uses keep-alive (it is not mandatory, for AppleTV, to send the Connection: keep-alive, just make sure the HTTP tool you use does not close the connection once it has received an answer) . The example below use RTSP/1.0 but HTTP/1.0 seems to be usable with no difference.

10.1. RTSP pairing (required only once)

START

The pair-pin-start POST request starts the procedure

client → server

POST /pair-pin-start RTSP/1.0
Connection: keep-alive

server → client

RTSP/1.0 200 OK
Server: AirTunes/320.20

STEP 1 - CONFIRM PIN

The pair-setup-pin POST request is used to display a PIN code on the AppleTV.

Build a plist :
TAG	VALUE	SIZE	DESCRIPTION
user	<unique id>	16	Up to 16 bytes unique ID to describe the device (e.g. MAC address)
method	pin	3	String 'pin' - AppleTV displays a 4 digit pin code

client → server

POST /pair-setup-pin RTSP/1.0
Content-Type: application/x-apple-binary-plist
Content-Length: 86
Connection: keep-alive
bplist00.....VmethodTuserSpin_..00:01:02:03:04:05. ..................................1

The AppleTV response is a plist :

TAG	VALUE	SIZE	DESCRIPTION
pk	<B>	256	256 bytes public key from AppleTV
salt	<salt>	16	Received salt from AppleTV

server → client

RTSP/1.0 200 OK
Content-Length: 342
Content-Type: application/x-apple-binary-plist
Server: AirTunes/320.20
bplist00.....RpkTsaltO....c.Li.4...L.............~....%k#..P2.5...G.U..Y..R..<...r..O....f#.|5ds........Nd..PtSp.g.....S..A..k..c.N...D.B$../....|..^.Y...J^I...h;.
.|6........H.H.8q8....L........]fw....k.....|..7B>....6.z....+.9Es.7(...8E...j.W....U
...f..`.H...HE........onv>f.O......7.;&C..U.z@{... ......….….......................,

STEP 2 - run SRP

Generate locally a 32 bytes random auth_secret (named <a>) that will be used for all further verification with the AppleTV - DO NOT LOOSE IT.

From that secret, create a public key <a_pub> using a Ed25519 ( Edwards-curve Digital Signature Algorithm - EdDSA) – it will be needed later, but can be re-created at any time.

Advice: read SRP6 documentation at http://srp.stanford.edu/design.html to get a better idea of the protocol:

  N    A large safe prime (N = 2q+1, where    from SHA-1, 2048
       q is prime) All arithmetic is done.
       modulo N
  g    A generator modulo N                   “              “
  H()  One-way hash function                  “              “
  k    Multiplier parameter                   calculated by SRP
  S    shared secret                          calculated by SRP
  K    shared secret hash                     <K> calculated by SRP (AppleTV special)
  s    User's salt                            <salt> received in step 1
  I    Username                               <unique id> of the client device
  p    Cleartext Password                     <pin> as it appears on ATV screen
  ^    (Modular) Exponentiation
  u    Random scrambling parameter            calculated by SRP
  a,b  Secret ephemeral values                a = <auth_secret>, A = g^a % N (calculated by SRP)
  A,B  Public ephemeral values                A = calculated by SRP, B = received from AppleTV
  x    Private key (derived from p and s)     calculated by SRP
  v    Password verifier                      calculated by SRP

Note: some SRP libraries seems to generate the proof M1 with

    M1 = H( H(N) ^ H(PAD(g)) | H(I) | s | PAD(A) | PAD(B) | K )

but AppleTV does not want <g> to be padded, so simply modify your tool to do

    M1 = H( H(N) ^ H(g) | H(I) | s | PAD(A) | PAD(B) | K )

(NB : ‘|’ represents a byte array concatenation, not a logical “or” and ^ is XOR)

Note: The calculation of <K>, the shared secret hash is not compliant with default SRP6

    K =H(S)

but AppleTV requires

    K = H(S | \x00\x00\x00\x00) | H(S | \x00\x00\x00\x01)

Now feed the modified SRP library with <unique id>, <pin>, <salt>, <A>, <B> and it will give you M1.

Build a plist:

TAG	VALUE	SIZE	DESCRIPTION
pk	<A>	256	The SRP6 public key corresponding to <a> (A = g ^<a> % N).
Should be calculated by the SRP library
proof	<M1>	20	The SRP6 public key corresponding to <a> (A = g ^<a> % N).
Should be calculated by the SRP library

client → server

POST /pair-setup-pin RTSP/1.0
Content-Type: application/x-apple-binary-plist
Content-Length: 347
Connection: keep-alive
bplist00.....RpkUproofO.....~.!..S|..5..M..)7..r.?.....j.N..0...[K.uu.. q+..O.0...c.!...\O......*.[k(.6.?Mv..-yS.......;k..n...@5....9.@.K.N.. ..... V.._k..........E.^}0.&...mvwpA=)X.}....OF...JZQ...o.,..(..G.g.{...0....wj,?...........G.m,..... .0.)..S....7...1.Q9PA.ni.d=....<=..}.O..2....d...... ..Z..j.... .....................................1

The AppleTV response is a plist :
TAG	VALUE	SIZE	DESCRIPTION
proof	<M2>	64	The M2 proof calculated by the server
This <M2> can be checked against the <M2> calculated by SRP for verification on the client side, It is optional for the client to verify this because if the AppleTV detects an error, an HTTP 470 will be responded.

server → client

RTSP/1.0 200 OK 
Content-Length: 75 
Content-Type: application/x-apple-binary-plist 
Server: AirTunes/320.20 
bplist00...UproofO...G.f.)....A....q.P)...................................(

STEP 3 (run AES)

This last step is to confirm the secret auth_secret <a>. It requires a sha512 digest, and an AES encryption in GCM (Galois Counter Mode, which provides encryption and signature). This builds an encrypted message <epk> with its signed <authTag>.

    Create the AES key with the first 16 bytes of a sha512 digest made with
        The string “Pair-Setup-AES-Key” (in UTF-8)
        The shared secret hash from SRP6 <K> (see above)
    Create the AES IV with the first 16 bytes of a sha512 digest made with
        The string “Pair-Setup-AES-IV” (in UTF-8)
        The shared secret hash from SRP6 <K> (see above)
        Add 0x01 to the last byte of the AES IV key
    Use this AES key and IV to encode the public key <a_pub>created with Ed25519 using AES in GCM
        The encrypted data is <epk> and the signature is <authTag>

Build a plist:

TAG	VALUE	SIZE	DESCRIPTION
epk	<epk>	32	Encrypted data
authTag	<tag>	64	Signature of data

client → server

POST /pair-setup-pin RTSP/1.0
Content-Type: application/x-apple-binary-plist
Content-Length: 116
bplist00.....SepkWauthTagO. .p..^.......vLk.&....&.(A.].....O..K...sW.&#..Q..... ..<...............................O

If the message is correct, the AppleTV should responds with a HTTP 200 and a plist which means that the auth_secret <a> is now registered in the AppleTV as a valid secret

TAG	VALUE	SIZE	DESCRIPTION
epk	<epk>	32	unused
authTag	<tag>	64	unused

These parameters do not seem to be used later in the protocol

server → client

RTSP/1.0 200 OK
Content-Length: 116
Content-Type: application/x-apple-binary-plist
Server: AirTunes/320.20
bplist00.....SepkWauthTagO. K.@O...E.&ED...Q

10.2. RTSP session authentication

Now, before initialing any audio, video or exchange with the AppleTV, each RTSP session must be authenticated. This means that after a TEARDOWN, the same protocol must happen again (only the authentication, not the pairing). The auth_secret <a> will now be used

STEP 1 – CREATE NEW KEYS

Generate locally a random 32 bytes number and use a Curve25519 [elliptic curve Diffie–Hellman](https://en.wikipedia.org/wiki/Elliptic_curve_Diffie%E2%80%93Hellman) (ECDH) algorithm to build a verifier key pair <v_pub> and <v_priv> (32 bytes each).

As above, retrieve the public key <a_pub> from the auth_secret <a> using Ed25519 (Edwards-curve Digital Signature Algorithm - EdDSA)

Concatenate <v_pub> and <a_pub>, lead by a 4 bytes header “\0x01\0x00\0x00\0x00” and send this in the body of an HTTP POST request (68 bytes):

    body =     “\0x01\0x00\0x00\0x00”<v_pub><a_pub>

This is NOT a plist

client → server

POST /pair-verify RTSP/1.0
Content-Type: application/octet-stream
Content-Length: 68
....\5...4...Q..J..C...b.CiT@R....s.>+..qQ.. .>+..qQ..

The AppleTV responds with a body containing 96 bytes of data. Again, this is NOT a plist, but just plain binary. The first 32 bytes are an AppleTV public key <atv_pub> and the remaining bytes (usually 64) are some data <atv_data> to be used in next step.

server → client

RTSP/1.0 200 OK
Content-Length: 96
Content-Type: application/octet-stream
Server: AirTunes/320.20.1
.............9...%....bN.KL9$k....N.........k.)...kI-..s_T...r.......Y.......9.41..h6..g....-..

STEP 2 - AES

This last step is to finalize the verification. It requires Ed25519, Curve25519, a sha512 digest, and an AES encryption in CTR (Counter) mode. This provides an encrypted message that will be sent in an HTTP/RTSP body

    Create a shared secret <shared> between <v_priv> and <atv_pub>, using Curve25519 algorithm
    Use Ed25519 signature algorithm to sign the concatenation of <v_pub> and <atv_pub> (in that order), using the keypair <a_pub> and <a>. Call the result <signed>
    Create the AES key with the first 16 bytes of a sha512 digest made with
        The string “Pair-Verify-AES-Key” (in UTF-8)
        The shared secret <shared> created on using Curve25519
    Create the AES IV with the first 16 bytes of a sha512 digest made with
        The string “Pair-Verify-AES-IV” (in UTF-8)
        The shared secret <shared> created on using Curve25519
    Use this AES key and IV to build a signature by encoding <atv_data> and <signed>. Encrypt <atv_data> first, discard the result and then encrypt <signed>. Although the first encrypted data is discarded, this is important due to the counter feature of AES CTR
        Encrypt <atv_data>, discard result
        Encrypt <signed> and keep result as the signature <signature> (64 bytes)
    Concatenate this <signature> with a 4 bytes header “\0x00\0x00\0x00\0x00” and send this in the body of an HTTP POST request (68 bytes):

client → server

POST /pair-verify RTSP/1.0
Content-Type: application/octet-stream
Content-Length: 68
....F.ATu.:.{..............X......."D2.C!....R;.P~....-....4.ZT......

The AppleTV should respond with an HTTP/RTSP 200 and the session (socket) is valid

server → client

RTSP/1.0 200 OK
Content-Length: 0
Content-Type: application/octet-stream
Server: AirTunes/320.20.1

10.3. Test vector

As this is an awful lot of cryptography where everything can and will go wrong, so here is a test vector to verify that you do step by step

PAIRING

<ID>    :366B4165DD64AD3A (as a string, not an HEX value)
<pk>    :4223ddb35967419ddfece40d6b552b797140129c1c262da1b83d413a7f9674aff834171336dabadf9faa95962331e44838d5f66c46649d583ee44827755651215dcd5881056f7fd7d6445b844ccc5793cc3bbd5887029a5abef8b173a3ad8f81326435e9d49818275734ef483b2541f4e2b99b838164ad5fe4a7cae40599fa41bd0e72cb5495bdd5189805da44b7df9b7ed29af326bb526725c2b1f4115f9d91e41638876eeb1db26ef6aed5373f72e3907cc72997ee9132a0dcafda24115730c9db904acbed6d81dc4b02200a5f5281bf321d5a3216a709191ce6ad36d383e79be76e37a2ed7082007c51717e099e7bedd7387c3f82a916d6aca2eb2b6ff3f3
<salt>  :d62c98fe76c77ad445828c33063fc36f
<A>     :47662731cbe1ba0b130dc5e65320dc2a4b60371e086212a7a55ed4a3653b2d1e861569309c97b4f88433564bd47f6de13ecc440db26998478b266eaa8195a81c28f89a989bc538c477be302fd96bb3fa809e9a94b0aac28d6a00aa057892ba26b2b2cad4d8ec6a9e4207754926c985c393feb6e8b7fb82bd8043709866d7b53a592a940d8e44a7d08fbbda51bf5c9091c251988236147364cb75ad5a4efbeed242fd78496f0cda365965255c8214bd264c259fa2f2a8bfec70eecb32d2ded4c5c35e5e802a22bf58f7cd629fb2f3b4a2498b95f63eab37be9fb0f75c3fcbea8c083d0311302ebc2c3bc0a0525ba5bf3fcffe5b5668b4905a8e6cdb70d89f4b1b
<a>     :a18b940d3e1302e932a64defccf560a0714b3fa2683bbe3cea808b3abfa58b7d
<a_pub> :0ceaa63dedd87d2da05ff0bdfbd99b5734911269c70664b9a74e04ae5cdbeca7
<M1>    :4b4e638bf08526e4229fd079675fedfd329b97ef
<K>     :9a689113a76b44583e73f9662eb172e830886ed988f04c6c0030f0e93c68784de27dbf30c5d151fb
<pin>   :1234 (as a string)
<aes_key>   :a043357cee40a9ae0731dd50859cccfb
<aes_iv>    :da36ea69a94d51d881086e9080dbaef8
<epk>       :5de0f61622b0d41bc098b07f229863f49e1a1c1030908b0ec620386e089a20c4
<tag>       :3b13d2e85f00555c6a05df5cb03a2105

VERIFYING

<v_pub>     :f5078944f29ec2bc3ffe5b04e17772b884ce6d1f88e255582e8b35dda8fa7f35
<atv_pub>   :d62c8c9548d836736978ad4d426df3495192407bbbb9466c9970794cdd2fe43a
<atv_data>  :3067a3ea868ade5c9fab43a8d5dc4d53ca1115dbf1c882888f877e85b65c3a82a61583f24c33bf0b9a6ec5c4ab2ecc555a939e7633557453854795e82f2d7ef6
<shared>    :b7085ca45bd640d966525cbdbc0745bd1d80aa6e6ee48270b60affba3cccac31
<aes_key>   :2556d9ef1780c8283eecf259fc7207af
<aes_iv>    :453404da307f780e6d50e52d7dc62325
<signed>    :82a0cf6cdba66df407fdeb51ac3884748e3a47c8de3f681d534299e707428ce19f6822d2bf925c5d197f1042e7c5b7160a764e42f9fbe33ce57b3704821cff0d
<signature> :89dfefdc253147f32f5dc00e4a7042ebccdec663a422c80c1dd5ab69e9cc3304be2de1b0620cdef4749ccdffb4a8f4c4f704124e00f07b6efc3a722f173418a5

10.4. Perl code example


use strict;
use strict;

use File::Spec::Functions;
use Data::Dumper;
use LWP::Simple;
use LWP;
use Data::Plist::BinaryWriter;
use Data::Plist::BinaryReader;
use feature qw(say);
use Crypt::SRP;
use Math::BigInt;
use Crypt::Digest::SHA512 qw (sha512);
use Crypt::AuthEnc::GCM qw(gcm_encrypt_authenticate gcm_decrypt_verify);
use Crypt::Ed25519;
use Crypt::Curve25519;
use Crypt::Mode::CTR;
use Encode qw(decode encode);

my $force  = 0;
my $host = 'http://192.168.1.10:7000';

sub step {
	my ($ua, $url, $param) = @_;
	my $req = HTTP::Request-&gt;new(POST =&gt; $url);
	
	return if $force;
	
	$req-&gt;header('Content-Type' =&gt; 'application/x-apple-binary-plist');
	# there was something strange with UA when set to itunes 12.x.y but can't remember what
	# $req-&gt;header('User-Agent' =&gt; 'iTunes/4.7.1 (Windows; N; Windows 7; 8664; EN; cp1252) SqueezeCenter, Squeezebox Server, Logitech Media Server');
	
	if (defined $param) {
		my $bplist = Data::Plist::BinaryWriter-&gt;new;
		$req-&gt;content($bplist-&gt;write($param));			 
	}	
	
	my $res = $ua-&gt;request($req);
	#say Dumper($res);
	return undef if !$res-&gt;content;
	
	my $bplist = Data::Plist::BinaryReader-&gt;new;
	my $data = $bplist-&gt;open_string($res-&gt;content)-&gt;data;	
	#say Dumper($data);
	
	return $data;
}

my $client_id = uc(unpack('H*', Crypt::PRNG::random_bytes(8)));
$client_id = '366B4165DD64AD3A' if ($force);
say ("&lt;ID&gt;    :", $client_id);

my $data;
my $param;
my $ua = LWP::UserAgent-&gt;new(keep_alive =&gt; 1);
$ua-&gt;timeout(2);

# step 0)
say "step ... 0";
step($ua, '$host/pair-pin-start');

# step 1)
say "step ... 1";
$param = { 'method' =&gt; 'pin', 'user' =&gt; $client_id};
$data = step($ua, '$host/pair-setup-pin', $param);

# step 2)
say "step ... 2";
my $client = Crypt::SRP-&gt;new('RFC5054-2048bit', 'SHA1');
my $pin;

if ($force) {
	$data-&gt;{pk} = Crypt::SRP::_bignum2bytes(Math::BigInt-&gt;new('0x4223ddb35967419ddfece40d6b552b797140129c1c262da1b83d413a7f9674aff834171336dabadf9faa95962331e44838d5f66c46649d583ee44827755651215dcd5881056f7fd7d6445b844ccc5793cc3bbd5887029a5abef8b173a3ad8f81326435e9d49818275734ef483b2541f4e2b99b838164ad5fe4a7cae40599fa41bd0e72cb5495bdd5189805da44b7df9b7ed29af326bb526725c2b1f4115f9d91e41638876eeb1db26ef6aed5373f72e3907cc72997ee9132a0dcafda24115730c9db904acbed6d81dc4b02200a5f5281bf321d5a3216a709191ce6ad36d383e79be76e37a2ed7082007c51717e099e7bedd7387c3f82a916d6aca2eb2b6ff3f3'));
	$data-&gt;{salt} = Crypt::SRP::_bignum2bytes(Math::BigInt-&gt;new('0xd62c98fe76c77ad445828c33063fc36f'));
	$client-&gt;{predefined_a} = Math::BigInt-&gt;new('0xa18b940d3e1302e932a64defccf560a0714b3fa2683bbe3cea808b3abfa58b7d');
	$pin = '1234';
} 

my ($A, $a) = $client-&gt;client_compute_A(32);
my $a_public = Crypt::Ed25519::eddsa_public_key($a);
say "&lt;pk&gt;    :", unpack("H*", $data-&gt;{pk});
say "&lt;salt&gt;  :", unpack("H*", $data-&gt;{salt});
say "&lt;A&gt;     :", unpack("H*", $A);
say "&lt;a&gt;     :", unpack("H*", $a);
say "&lt;a_pub&gt; :", unpack("H*", $a_public);
exit if !$client-&gt;client_verify_B($data-&gt;{pk});

if (!$force) {
	print "enter PIN: ";
	$pin = &lt;STDIN&gt;;
	chomp($pin);
}	

$client-&gt;client_init($client_id, $pin, $data-&gt;{salt});
my $M1 = $client-&gt;client_compute_M1;
say "&lt;M1&gt;    :", unpack("H*", $M1);

$param = { 'pk' =&gt; $A, 'proof' =&gt; $M1 };
$data = step($ua, '$host/pair-setup-pin', $param);

#exit if !$client-&gt;client_verify_M2($data-&gt;{proof});
my $K = $client-&gt;get_secret_K;
say "&lt;K&gt;     :", unpack("H*", $K);

# step 3)
say "step ... 3";
my $sha = Crypt::Digest::SHA512-&gt;new;

$sha-&gt;add( encode('UTF-8','Pair-Setup-AES-Key') );
$sha-&gt;add( $K );
my $aes_key = substr($sha-&gt;digest, 0, 16);
say "&lt;aes_key&gt;     :", unpack("H*", $aes_key);

$sha-&gt;reset;
$sha-&gt;add( encode('UTF-8','Pair-Setup-AES-IV') );
$sha-&gt;add( $K );
my $aes_iv = substr($sha-&gt;digest, 0, 16);
substr($aes_iv, -1, 1) = pack('C', unpack('C', substr($aes_iv, -1, 1)) + 1);
say "&lt;aes_iv&gt;      :", unpack("H*", $aes_iv);

my ($epk, $tag) = gcm_encrypt_authenticate('AES', $aes_key, $aes_iv, '', $a_public);
say "&lt;epk&gt;         :", unpack("H*", $epk);
say "&lt;tag&gt;         :", unpack("H*", $tag);

$param = { 'epk' =&gt; $epk, 'authTag' =&gt; $tag };
$data = step($ua, '$host/pair-setup-pin', $param);

if (defined $data) {
	say "SUCCESS";
} else {
	say "FAILED";	
}

my $credentials = $client_id . ":" . unpack("H*", $a);
say "credentials   :", $credentials;

# ============================= VERIFICATION ===================================

# verification 1)
my ($client_id, $a) = split(/:/, $credentials);
$a = pack("H*", $a);
my $a_public = Crypt::Ed25519::eddsa_public_key($a);
say "a_pub         :", unpack("H*", $a_public);

say "verify ... 1";
my $verifier = Crypt::Curve25519-&gt;new();
my $verify_secret_hex;
if ($force) {
	$verify_secret_hex = $verifier-&gt;secret_key( unpack('H*', $a ) );
} else {
	$verify_secret_hex = $verifier-&gt;secret_key( unpack('H*', Crypt::PRNG::random_bytes(32)) );
}

my $verify_public = pack("H*", $verifier-&gt;public_key( $verify_secret_hex ));
say "verify_pub    :", unpack("H*", $verify_public);

my $req = HTTP::Request-&gt;new(POST =&gt; '$host/pair-verify');
$req-&gt;header('Content-Type' =&gt; 'application/octet-stream');
$req-&gt;content("\x01\x00\x00\x00" . $verify_public . $a_public );			 
my $res = $ua-&gt;request($req);
#say Dumper($res);

$data = $res-&gt;content;
if ($force) {
	$data = pack("H*", 'd62c8c9548d836736978ad4d426df3495192407bbbb9466c9970794cdd2fe43a3067a3ea868ade5c9fab43a8d5dc4d53ca1115dbf1c882888f877e85b65c3a82a61583f24c33bf0b9a6ec5c4ab2ecc555a939e7633557453854795e82f2d7ef6');
}	

my $atv_public = substr($data, 0, 32);
my $atv_data = substr($data, 32);
say "atv_public    :", unpack("H*", $atv_public);
say "atv_data      :", unpack("H*", $atv_data);

# verification 2)
say "verify ... 2";

my $shared_secret = pack("H*", $verifier-&gt;shared_secret( $verify_secret_hex, unpack("H*", $atv_public)));
say "shared_secret :", unpack("H*", $shared_secret);

my $sha = Crypt::Digest::SHA512-&gt;new;

$sha-&gt;add( encode('UTF-8','Pair-Verify-AES-Key') );
$sha-&gt;add( $shared_secret );
my $aes_key = substr($sha-&gt;digest, 0, 16);
say "aes_key       :", unpack("H*", $aes_key);

$sha-&gt;reset;
$sha-&gt;add( encode('UTF-8','Pair-Verify-AES-IV') );
$sha-&gt;add( $shared_secret );
my $aes_iv = substr($sha-&gt;digest, 0, 16);
say "aes_iv        :", unpack("H*", $aes_iv);

my $signed = Crypt::Ed25519::eddsa_sign($verify_public . $atv_public, $a_public, $a);
#say "buf: ", unpack("H*", $verify_public . $atv_public);
say "signed        :", unpack("H*", $signed);

my $m = Crypt::Mode::CTR-&gt;new('AES', 1);
$m-&gt;start_encrypt($aes_key, $aes_iv);
$m-&gt;add($atv_data);
my $signature = $m-&gt;add($signed);
$signature = "\x00\x00\x00\x00" . $signature; 
say "signature     :", unpack("H*", $signature);

my $req = HTTP::Request-&gt;new(POST =&gt; '$host/pair-verify');
$req-&gt;header('Content-Type' =&gt; 'application/octet-stream');
$req-&gt;content($signature);			 
my $res = $ua-&gt;request($req);

if ($res-&gt;is_success) {
	say "VERIFIED";
} else {
	say "FAILED";	
}