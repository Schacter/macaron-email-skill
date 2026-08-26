# Macaron HTML Email Template Reference

Read `references/brand-guide.md` for colors, fonts, and links before writing any email HTML.

## Boilerplate Structure

Every Macaron email follows this skeleton. Replace `{{...}}` placeholders.

```html
<!DOCTYPE html>
<html lang="en" xmlns="http://www.w3.org/1999/xhtml" xmlns:v="urn:schemas-microsoft-com:vml" xmlns:o="urn:schemas-microsoft-com:office:office">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="color-scheme" content="light">
    <meta name="supported-color-schemes" content="light">
    <title>{{email_title}}</title>
    <!--[if mso]>
    <noscript><xml><o:OfficeDocumentSettings><o:PixelsPerInch>96</o:PixelsPerInch></o:OfficeDocumentSettings></xml></noscript>
    <![endif]-->
    <style>
        body, table, td, a { -webkit-text-size-adjust: 100%; -ms-text-size-adjust: 100%; }
        table, td { mso-table-lspace: 0pt; mso-table-rspace: 0pt; }
        img { -ms-interpolation-mode: bicubic; border: 0; height: auto; line-height: 100%; outline: none; text-decoration: none; }
        body { margin: 0 !important; padding: 0 !important; width: 100% !important; }
        a { text-decoration: none; }
        @media screen and (max-width: 620px) {
            .container { width: 100% !important; }
            .px { padding-left: 28px !important; padding-right: 28px !important; }
            .h1 { font-size: 28px !important; line-height: 36px !important; }
            .cta a { display: block !important; }
            .grid-td { display: block !important; width: 100% !important; padding-bottom: 12px !important; }
        }
    </style>
</head>
<body style="margin:0; padding:0; background-color:#FFFDF7;">
<!-- Preheader -->
<div style="display:none; font-size:1px; line-height:1px; max-height:0; max-width:0; opacity:0; overflow:hidden; mso-hide:all; font-family:sans-serif;">
    {{preheader_text}}&nbsp;&zwnj;&nbsp;&zwnj;&nbsp;&zwnj;&nbsp;&zwnj;&nbsp;&zwnj;&nbsp;&zwnj;&nbsp;&zwnj;&nbsp;&zwnj;
</div>

<!-- Background -->
<table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0" style="background-color:#FFFDF7; background-image:linear-gradient(180deg, #FFFDF7 0%, #f9f7f1 55%, #f7f5ef 100%);">
<tr><td align="center" style="padding:40px 16px;">

<!-- Card -->
<table role="presentation" class="container" width="600" cellpadding="0" cellspacing="0" border="0" style="width:600px; max-width:600px; background-color:#ffffff; border-radius:28px; box-shadow:0 18px 50px rgba(0,0,0,0.08); overflow:hidden;">

    <!-- Logo -->
    <tr><td class="px" align="center" style="padding:44px 56px 8px 56px;">
        <table role="presentation" cellpadding="0" cellspacing="0" border="0"><tr>
            <td style="vertical-align:middle;"><img src="https://macaron-system.oss-ap-southeast-1.aliyuncs.com/image/favicon.png" width="40" height="40" alt="Macaron" style="display:block; width:40px; height:40px; border:0;"></td>
            <td style="vertical-align:middle; padding-left:12px;"><span style="font-family:'Georgia','Times New Roman',serif; font-size:24px; letter-spacing:0.5px; color:#1B1B1D; font-weight:400;">Macaron</span></td>
        </tr></table>
    </td></tr>

    <!-- Headline -->
    <tr><td class="px" align="center" style="padding:22px 56px 0 56px;">
        <h1 class="h1" style="margin:0; font-family:'Georgia','Times New Roman',serif; font-size:34px; line-height:42px; color:#1B1B1D; font-weight:400;">{{headline}}</h1>
    </td></tr>

    <!-- Body -->
    <tr><td class="px" align="center" style="padding:16px 62px 0 62px;">
        <p style="margin:0; font-family:'Helvetica Neue',Helvetica,Arial,sans-serif; font-size:17px; line-height:29px; color:#595856;">{{body_copy}}</p>
    </td></tr>

    <!-- {{content_block}} -->

    <!-- CTA -->
    <tr><td class="px cta" align="center" style="padding:32px 56px 10px 56px;">
        <!--[if mso]>
        <v:roundrect xmlns:v="urn:schemas-microsoft-com:vml" xmlns:w="urn:schemas-microsoft-com:office:word" href="https://macaronop.onelink.me/vyDZ/y4l01170" style="height:52px;v-text-anchor:middle;width:280px;" arcsize="52%" strokecolor="#FF5A70" fillcolor="#FF5A70">
            <w:anchorlock/><center style="color:#ffffff;font-family:Helvetica,Arial,sans-serif;font-size:17px;font-weight:bold;">{{cta_label}}</center>
        </v:roundrect>
        <![endif]-->
        <!--[if !mso]><!-->
        <a href="https://macaronop.onelink.me/vyDZ/y4l01170" target="_blank"
           style="display:inline-block; font-family:'Helvetica Neue',Helvetica,Arial,sans-serif; font-size:17px; font-weight:600; color:#ffffff; background-image:linear-gradient(98deg, #FFC300 0%, #FF5A70 50%, #F63B3B 100%); background-color:#FF5A70; padding:16px 46px; border-radius:30px; box-shadow:0 8px 20px rgba(255,90,112,0.35);">
            {{cta_label}}
        </a>
        <!--<![endif]-->
    </td></tr>

    <!-- {{ps_block}} (optional, only if user requests) -->

    <!-- Divider -->
    <tr><td class="px" style="padding:0 56px;">
        <table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0"><tr><td style="border-top:1px solid #E8E5DC; font-size:0; line-height:0;">&nbsp;</td></tr></table>
    </td></tr>

</table>
<!-- /Card -->

<!-- Sub-footer -->
<table role="presentation" class="container" width="600" cellpadding="0" cellspacing="0" border="0" style="width:600px; max-width:600px;">
<tr><td align="center" style="padding:22px 40px 8px 40px;">
    <p style="margin:0; font-family:'Helvetica Neue',Helvetica,Arial,sans-serif; font-size:12px; line-height:20px; color:#ABAAA6;">
        You&rsquo;re receiving this because you signed up for Macaron.<br>
        <a href="{{unsubscribe_url}}" target="_blank" style="color:#ABAAA6; text-decoration:underline;">Unsubscribe</a>
        &nbsp;&middot;&nbsp;&copy; Macaron
    </p>
</td></tr>
</table>

</td></tr>
</table>
</body>
</html>
```

## 2×2 Grid Block

For checklists and help cards. Insert at `{{content_block}}`.

```html
<!-- Grid label -->
<tr><td class="px" style="padding:32px 56px 0 56px;">
    <p style="margin:0; font-family:'Helvetica Neue',Helvetica,Arial,sans-serif; font-size:12px; font-weight:700; letter-spacing:1.5px; text-transform:uppercase; color:#ABAAA6;">{{section_label}}</p>
</td></tr>
<!-- Grid -->
<tr><td class="px" style="padding:16px 56px 0 56px;">
    <table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0">
    <tr>
    <!-- Card 1 (highlighted = first card) -->
    <td class="grid-td" width="50%" style="vertical-align:top; padding-right:6px;">
        <table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0" style="background-color:#fff8f1; border:1.5px solid #FF5A70; border-radius:16px;">
        <tr><td style="padding:24px 20px;">
            <div style="width:36px; height:36px; background-color:#fff0f3; border-radius:10px; text-align:center; line-height:36px; font-size:18px; margin-bottom:14px;">{{icon}}</div>
            <p style="margin:0 0 6px; font-family:'Helvetica Neue',Helvetica,Arial,sans-serif; font-size:15px; font-weight:700; color:#1B1B1D;">{{card_title}}</p>
            <p style="margin:0; font-family:'Helvetica Neue',Helvetica,Arial,sans-serif; font-size:13px; line-height:21px; color:#665f5a; font-style:italic;">{{card_desc}}</p>
        </td></tr>
        </table>
    </td>
    <!-- Card 2 (default) -->
    <td class="grid-td" width="50%" style="vertical-align:top; padding-left:6px;">
        <table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0" style="background-color:#f7f5ef; border-radius:16px;">
        <tr><td style="padding:24px 20px;">
            <div style="width:36px; height:36px; background-color:#f0ede5; border-radius:10px; text-align:center; line-height:36px; font-size:18px; margin-bottom:14px;">{{icon}}</div>
            <p style="margin:0 0 6px; font-family:'Helvetica Neue',Helvetica,Arial,sans-serif; font-size:15px; font-weight:700; color:#1B1B1D;">{{card_title}}</p>
            <p style="margin:0; font-family:'Helvetica Neue',Helvetica,Arial,sans-serif; font-size:13px; line-height:21px; color:#595856; font-style:italic;">{{card_desc}}</p>
        </td></tr>
        </table>
    </td>
    </tr>
    <tr>
    <!-- Card 3, Card 4 — same pattern as Card 2, add padding-top:12px -->
    </tr>
    </table>
</td></tr>
```

## Help Cards Block (Discord)

```html
<tr><td class="px" style="padding:24px 56px 0 56px;">
    <p style="margin:0 0 16px; font-family:'Helvetica Neue',Helvetica,Arial,sans-serif; font-size:12px; font-weight:700; letter-spacing:1.5px; text-transform:uppercase; color:#ABAAA6;">Need more help?</p>
</td></tr>
<tr><td class="px" style="padding:0 56px 32px 56px;">
    <table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0">
    <tr>
    <td class="grid-td" width="50%" style="vertical-align:top; padding-right:6px;">
        <table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0" style="background-color:#f7f5ef; border-radius:14px;">
        <tr><td style="padding:20px 16px; text-align:center;">
            <div style="font-size:22px; margin-bottom:8px;">{{icon}}</div>
            <p style="margin:0 0 4px; font-family:'Helvetica Neue',Helvetica,Arial,sans-serif; font-size:14px; font-weight:600; color:#1B1B1D;">{{title}}</p>
            <p style="margin:0 0 10px; font-family:'Helvetica Neue',Helvetica,Arial,sans-serif; font-size:12px; line-height:18px; color:#595856;">{{desc}}</p>
            <a href="https://discord.gg/Stvd7Hv6K2" target="_blank" style="font-family:'Helvetica Neue',Helvetica,Arial,sans-serif; font-size:12px; color:#FF5A70; text-decoration:underline;">{{link_label}} &rarr;</a>
        </td></tr>
        </table>
    </td>
    <td class="grid-td" width="50%" style="vertical-align:top; padding-left:6px;">
        <!-- Same structure, second card -->
    </td>
    </tr>
    </table>
</td></tr>
```


## Feature Hero Block

For feature-announcement emails when a hero image or GIF is available.

```html
<tr><td class="px" style="padding:28px 56px 0 56px;">
    <table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0" style="background-color:#f7f5ef; border-radius:16px;">
    <tr>
        <td width="42%" style="padding:18px 0 18px 18px; vertical-align:middle;">
            <img src="{{hero_image_url}}" width="210" alt="{{hero_image_alt}}" style="display:block; width:100%; max-width:210px; border:0; border-radius:12px;">
        </td>
        <td width="58%" style="padding:18px 18px 18px 16px; vertical-align:middle;">
            <p style="margin:0 0 8px; font-family:'Helvetica Neue',Helvetica,Arial,sans-serif; font-size:12px; font-weight:700; letter-spacing:1.5px; text-transform:uppercase; color:#FF5A70;">{{feature_kicker}}</p>
            <h2 style="margin:0 0 10px; font-family:'Georgia','Times New Roman',serif; font-size:24px; line-height:32px; font-weight:400; color:#1B1B1D;">{{feature_title}}</h2>
            <p style="margin:0; font-family:'Helvetica Neue',Helvetica,Arial,sans-serif; font-size:15px; line-height:24px; color:#595856;">{{feature_copy}}</p>
        </td>
    </tr>
    </table>
</td></tr>
```

## Prompt Gallery Block

For weekly-digest or prompt roundup emails.

```html
<tr><td class="px" style="padding:28px 56px 0 56px;">
    <table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0">
    <tr>
        <td class="grid-td" width="50%" style="vertical-align:top; padding-right:6px;">
            <table role="presentation" width="100%" cellpadding="0" cellspacing="0" border="0" style="background-color:#f7f5ef; border-radius:16px; overflow:hidden;">
            <tr><td style="padding:0;">
                <img src="{{thumb_url}}" width="100%" alt="{{thumb_alt}}" style="display:block; width:100%; border:0;">
            </td></tr>
            <tr><td style="padding:18px 18px 20px 18px;">
                <p style="margin:0 0 6px; font-family:'Helvetica Neue',Helvetica,Arial,sans-serif; font-size:15px; font-weight:700; color:#1B1B1D;">{{prompt_title}}</p>
                <p style="margin:0 0 10px; font-family:'Helvetica Neue',Helvetica,Arial,sans-serif; font-size:13px; line-height:21px; color:#595856;">{{prompt_copy}}</p>
                <p style="margin:0; font-family:'Courier New',Courier,monospace; font-size:12px; letter-spacing:0.5px; color:#FF5A70;">{{prompt_code}}</p>
            </td></tr>
            </table>
        </td>
        <td class="grid-td" width="50%" style="vertical-align:top; padding-left:6px;">
            <!-- Repeat the same structure for the second card -->
        </td>
    </tr>
    </table>
</td></tr>
```


## P.S. Block (optional)

```html
<tr><td class="px" align="center" style="padding:22px 62px 12px 62px;">
    <p style="margin:0; font-family:'Helvetica Neue',Helvetica,Arial,sans-serif; font-size:14px; line-height:24px; color:#ABAAA6;">
        P.S. Join our <a href="https://discord.gg/Stvd7Hv6K2" target="_blank" style="color:#FF5A70; text-decoration:underline;">Discord</a> or reply here. I read every message.
    </p>
</td></tr>
```

## Key Rules

- Keep the main visual language anchored in `references/brand-guide.md`; secondary accents can vary when content or hierarchy benefits
- Highlighted card: `background-color:#fff8f1; border:1.5px solid #FF5A70`
- Default card: `background-color:#f7f5ef`
- Link color: `#FF5A70` (brand-pink), never blue or purple
- Marketing/lifecycle emails include a visible `{{unsubscribe_url}}` footer link when the variable is available
- `List-Unsubscribe` and `List-Unsubscribe-Post` belong to the sending system's email headers, not the HTML body
- Table-based layout only — no flexbox, no grid CSS
- Inline all styles
- Preheader auto-generated, hidden with `display:none`
