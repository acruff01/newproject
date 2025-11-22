# Full-Width Background Implementation Guide

## The Problem
The custom body block's background color wasn't spanning the full width of the email container, especially on mobile devices.

## The Solution

### 1. Add CSS Class to Your Template

Add this CSS to your template's `<style>` section (add it after the existing `.container` styles, around line 160):

```css
/* Full-width background class for custom body blocks */
.full-width-bg {
	width: 100% !important;
	max-width: 600px;
	min-width: 100% !important;
	background-color: inherit;
}

.full-width-bg td {
	width: 100% !important;
}

@media screen and (max-width: 600px) {
	.full-width-bg {
		width: 100% !important;
		max-width: 600px;
		min-width: 100% !important;
	}
}
```

### 2. Update Your Custom Body Block

**Key Changes:**
1. Added `class="full-width-bg"` to the inner table
2. Added `width:100% !important; min-width:100% !important;` to inline styles
3. Added `width:100% !important;` to the inner td element
4. Added `bgcolor="{replacement~bgcolor}"` attribute to the table for better email client support

**Updated Custom Body Block:**

```html
<!-- Universal Body Copy Block – bulletproof version with full-width background -->
<table role="presentation" width="100%" cellspacing="0" cellpadding="0" border="0">
  <!-- Top margin above the colored panel -->
  <tr>
    <td height="{replacement~margintop}" style="font-size:0; line-height:0;">&nbsp;</td>
  </tr>
  <!-- Colored panel -->
  <tr>
    <td align="center" width="100%" style="padding:0; width:100%;">
      <!-- Inner panel table: bounded by 600px but allowed to be 100% on mobile -->
      <table role="presentation"
             class="full-width-bg"
             width="600"
             cellspacing="0"
             cellpadding="0"
             border="0"
             bgcolor="{replacement~bgcolor}"
             style="width:100% !important; max-width:600px; min-width:100% !important; background-color:{replacement~bgcolor};">
        <tr>
          <td width="100%"
              bgcolor="{replacement~bgcolor}"
              style="background-color:{replacement~bgcolor} !important;
                     padding:{replacement~padtop}px {replacement~padright}px {replacement~padbottom}px {replacement~padleft}px;
                     width:100% !important;">
            <!-- RTE content; inherits font family/size/color from .story -->
            <div class="rteCell"
                 style="line-height:{replacement~lineheight}; mso-line-height-rule:exactly; display:block; width:100%;">
              {replacement~rtecontent}
            </div>
          </td>
        </tr>
      </table>
    </td>
  </tr>
  <!-- Bottom margin below the colored panel -->
  <tr>
    <td height="{replacement~marginbottom}" style="font-size:0; line-height:0;">&nbsp;</td>
  </tr>
</table>
```

## How It Works

1. **Desktop (600px)**: The background spans the full 600px width of the email container
2. **Mobile (<600px)**: The background spans 100% of the viewport width
3. **Email Clients**: The combination of inline styles, CSS class, and bgcolor attribute ensures compatibility across email clients (Outlook, Gmail, Apple Mail, etc.)

## Why This Works

- `width:100% !important` - Forces full width
- `min-width:100% !important` - Ensures the element doesn't shrink below 100% (critical for some email clients)
- `max-width:600px` - Caps the width at 600px on desktop
- `bgcolor` attribute - Fallback for email clients that don't support CSS background-color
- Inline styles + CSS class - Covers all email client scenarios

## Testing Checklist

✓ Test in Gmail (web, iOS, Android)
✓ Test in Outlook (desktop, web, mobile)
✓ Test in Apple Mail (macOS, iOS)
✓ Test on mobile devices (various screen sizes)
✓ Test with different background colors
✓ Verify content padding is maintained

