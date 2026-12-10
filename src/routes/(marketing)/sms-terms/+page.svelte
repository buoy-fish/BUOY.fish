<script lang="ts">
  import { WebsiteName } from "./../../../config"
</script>

<svelte:head>
  <title>SMS / Mobile Messaging Terms - {WebsiteName}</title>
  <meta
    name="description"
    content="SMS and mobile messaging terms for the Buoy-Fish, Inc. mobile messaging program: how to opt in, message types, frequency, rates, and how to opt out (STOP) or get help (HELP)."
  />
</svelte:head>

<div class="pb-16 px-4">
  <div class="max-w-3xl mx-auto">
    <h1 class="text-3xl lg:text-4xl font-bold mb-2">
      SMS / Mobile Messaging Terms &amp; Conditions
    </h1>
    <p class="text-sm text-base-content/60 mb-8">
      Buoy-Fish, Inc. (buoy.fish) &mdash; Effective date: December 9, 2026
    </p>

    <div class="prose max-w-none">
      <h2>1. Program description</h2>
      <p>
        The Buoy-Fish, Inc. mobile messaging program sends text (SMS) messages
        to customers and prospective customers who have opted in to receive
        them, from our toll-free number <strong>+1 (866) 486-3941</strong>.
        Buoy.Fish is a maritime asset tracking platform that helps fishing
        operations track their gear and prevent gear loss. We send the following
        types of messages:
      </p>
      <ul>
        <li>
          <strong>Account and login verification codes</strong> (one-time
          passcodes), sent when you request to sign in to or verify your account
          at
          <a href="https://app.buoy.fish">app.buoy.fish</a> using your phone number.
        </li>
        <li>
          <strong>Account and service notifications</strong> related to your Buoy.Fish
          account, including an invitation to join your organization&rsquo;s account
          when it was set up with your mobile number.
        </li>
        <li>
          <strong>Lost-gear alerts</strong>: one text when a unit you marked
          lost (or were told was lost) reports a position, with a link to where
          it is. Sent only if you ticked &ldquo;Text me&rdquo; for that unit.
        </li>
        <li>
          <strong>Gateway outage alerts</strong>: a text when a gateway you
          installed or manage goes offline, for gateway installers and operators
          who agreed to receive them.
        </li>
        <li>
          <strong>Customer care messages</strong> replying to inquiries you send
          us (for example, through our
          <a href="/contact_us">contact form</a>).
        </li>
      </ul>
      <p>
        We do not send marketing or promotional text messages under this
        program.
      </p>

      <h2>2. Example messages</h2>
      <p>Messages you receive from us will look like these examples:</p>
      <ul>
        <li>
          &ldquo;Your Buoy.Fish verification code is 482913. This code expires
          in 10 minutes.&rdquo;
        </li>
        <li>
          &ldquo;Buoy.Fish: Thanks for reaching out about gear tracking for your
          fleet. Are you available for a quick call this week? Reply STOP to opt
          out, HELP for help.&rdquo;
        </li>
        <li>
          &ldquo;Buoy.Fish: Your buoy Rudder Fishing Swordfish reported a
          position: https://app.buoy.fish/a/lost/&hellip; 27.16610,
          -114.43020&rdquo;
        </li>
        <li>
          &ldquo;Buoy.Fish: your gateway Punta Abreojos 2 is offline since Dec
          9, 8:00 AM, 3 days after install. 4 buoys can&rsquo;t report. Reply
          STOP to stop these texts.&rdquo;
        </li>
        <li>
          &ldquo;Buoy.Fish: Your account email address was changed. If this
          wasn&rsquo;t you, contact support@buoy.fish. Reply STOP to opt out,
          HELP for help.&rdquo;
        </li>
      </ul>

      <h2>3. How you opt in</h2>
      <p>You can consent to receive text messages from us by:</p>
      <ul>
        <li>
          Checking the SMS consent checkbox next to the phone number field on
          our <a href="/contact_us">contact form</a>. The checkbox is optional
          and is never pre-checked.
        </li>
        <li>
          Entering your mobile number and requesting a verification code when
          signing up for or signing in to your account at
          <a href="https://app.buoy.fish">app.buoy.fish</a>.
        </li>
        <li>
          For lost-gear alerts: ticking &ldquo;Text me when it reports a
          position&rdquo; when you mark a unit lost, or on the lost-unit notice
          in your dashboard. The box is optional and never pre-checked, and it
          states that you will receive one text, that message and data rates may
          apply, and how to reply STOP or HELP. A new number is confirmed by a
          one-time code first.
        </li>
        <li>
          For gateway outage alerts: answering yes when we ask you by email, or
          telling a Buoy.Fish team member that you want them, which we record
          with the date.
        </li>
      </ul>
      <figure>
        <img
          src="/images/sms-opt-in/lost-unit-card.png"
          alt="The Mark-as-lost card with the optional &ldquo;Text me when it reports a position&rdquo; checkbox and its disclosure"
          width="448"
          height="596"
        />
        <img
          src="/images/sms-opt-in/lost-unit-banner.png"
          alt="The lost-unit notice with the optional &ldquo;Text me&rdquo; checkbox and its disclosure"
          width="1216"
          height="306"
        />
        <figcaption>Where you opt in to a lost-gear alert.</figcaption>
      </figure>
      <p>
        <strong>
          Consent to receive text messages is not a condition of any purchase
        </strong>
        or of using the Buoy.Fish service. You can always use email-based sign-in
        instead, and you can contact us without providing a phone number.
      </p>

      <h2>4. Message frequency</h2>
      <p>
        <strong>Message frequency varies.</strong> Verification codes are sent only
        when you request them. A lost-gear alert is one text per unit you ask about.
        Gateway outage alerts are sent only while a gateway is offline. Account notifications
        and customer care messages are occasional and depend on your account activity
        and inquiries.
      </p>

      <h2>5. Cost</h2>
      <p>
        <strong>Message and data rates may apply.</strong> Charges are billed by
        your mobile carrier according to your mobile plan. Buoy-Fish, Inc. does not
        charge for text messages.
      </p>

      <h2>6. How to opt out</h2>
      <p>
        <strong>Reply STOP to unsubscribe at any time.</strong> After you text
        STOP, we will send one final message confirming that you have been
        unsubscribed, and you will receive no further messages from this
        program. If you use SMS-based sign-in, you can also switch to
        email-based sign-in in your account settings, or contact us at
        <a href="mailto:support@buoy.fish">support@buoy.fish</a> to have your number
        removed.
      </p>

      <h2>7. Help and support</h2>
      <p>
        <strong>Reply HELP for help</strong> at any time, or contact us at
        <a href="mailto:support@buoy.fish">support@buoy.fish</a> or
        <strong>+1 (866) 486-3941</strong>.
      </p>

      <h2>8. Privacy</h2>
      <p>
        Our <a href="/privacy">Privacy Policy</a> describes how we handle your
        phone number and messaging data. No mobile information will be shared
        with third parties or affiliates for marketing or promotional purposes.
        Your use of our services is also governed by our
        <a href="/terms">Terms of Service</a>.
      </p>

      <h2>9. Carrier disclaimer</h2>
      <p>
        Carriers are not liable for delayed or undelivered messages. Messages
        are supported on major US carriers (AT&amp;T, T-Mobile, Verizon, and
        others); message delivery is subject to effective transmission from your
        network operator.
      </p>

      <h2>Contact us</h2>
      <p>
        Buoy-Fish, Inc.<br />
        Email: <a href="mailto:support@buoy.fish">support@buoy.fish</a><br />
        Phone: +1 (866) 486-3941<br />
        Web: <a href="https://buoy.fish">buoy.fish</a>
      </p>
    </div>
  </div>
</div>
