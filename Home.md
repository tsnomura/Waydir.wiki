Welcome to the Waydir wiki!

windows generators

[3d-model-iges.json](https://github.com/user-attachments/files/33381604/3d-model-iges.json)

[3d-model-step.json](https://github.com/user-attachments/files/33381606/3d-model-step.json)

[3d-model.json](https://github.com/user-attachments/files/33381607/3d-model.json)

[comsol-mph.json](https://github.com/user-attachments/files/33381608/comsol-mph.json)

[ico-preview.json](https://github.com/user-attachments/files/33381609/ico-preview.json)

[office-thumbnail.json](https://github.com/user-attachments/files/33381610/office-thumbnail.json)

[pdf-page.json](https://github.com/user-attachments/files/33381612/pdf-page.json)

[svg-preview.json](https://github.com/user-attachments/files/33381613/svg-preview.json)

[video-thumbnail.json](https://github.com/user-attachments/files/33381614/video-thumbnail.json)

windows font generator

[font-preview.json](https://github.com/user-attachments/files/33389863/font-preview.json)``

`param([string]$FontPath)
. "$PSScriptRoot\font-preview-lib.ps1"

$blocks = Get-FontBlocks $FontPath
Write-Output $blocks.Count
`

`Add-Type -AssemblyName System.Drawing
Add-Type -AssemblyName PresentationCore

function Get-FontGlyphTypeface([string]$Path) {
  foreach ($suffix in @('', '#0', '#1')) {
    try {
      return New-Object System.Windows.Media.GlyphTypeface((New-Object System.Uri($Path + $suffix)))
    } catch {}
  }
  return $null
}

function Test-FontHasChars($GlyphTypeface, [string]$Chars) {
  if ($null -eq $GlyphTypeface) { return $false }
  foreach ($ch in $Chars.ToCharArray()) {
    $idx = 0
    $has = $GlyphTypeface.CharacterToGlyphMap.TryGetValue([int][char]$ch, [ref]$idx)
    if (-not $has -or $idx -eq 0) { return $false }
  }
  return $true
}

# Ordered content blocks for Quick Look's paged preview, picked per-font from
# what it actually has glyphs for (not just assumed from the extension) — a
# font with Japanese glyphs gets that sample as its first page, ahead of the
# Latin ones; a font without it never shows a blank/tofu page for content it
# can't render. Falls back to the Latin blocks if detection finds nothing at
# all (e.g. a script GlyphTypeface can't identify), so there's always at
# least one page.
function Get-FontBlocks([string]$FontPath) {
  $gt = Get-FontGlyphTypeface $FontPath
  $hasLatin = Test-FontHasChars $gt 'Ag'
  $hasJapanese = Test-FontHasChars $gt 'あ字'

  $latinBlocks = @(
    @{ Text = "ABCDEFGHIJKLM`nNOPQRSTUVWXYZ"; Size = 38 },
    @{ Text = "abcdefghijklm`nnopqrstuvwxyz"; Size = 38 },
    @{ Text = "0123456789`n!?@#$%&*()+="; Size = 38 },
    @{ Text = "The quick brown fox`njumps over the lazy dog"; Size = 38 }
  )
  $japaneseBlock = @{
    Text = "これは、フォントの見本です。`n平仮名、片仮名、漢字を`nいっしょにプレビューします。"
    Size = 32
  }

  $blocks = @()
  if ($hasJapanese) { $blocks += $japaneseBlock }
  if ($hasLatin) { $blocks += $latinBlocks }
  if ($blocks.Count -eq 0) { $blocks += $latinBlocks }

  return ,$blocks
}

# The grid thumbnail's glyphs — same detection and the same Japanese-first
# priority as Get-FontBlocks, so a font that can't actually render "Ag"
# doesn't show it as a tile full of tofu, and a font with both scripts
# thumbnails the same script its preview opens on. Two characters even for
# the Japanese case (not just one): CharacterToGlyphMap only proves a
# codepoint maps to *some* glyph ID, not that the glyph has a visible
# outline — a decorative font can map a character to an intentionally blank
# placeholder glyph, which this can't detect. Two characters means one
# being blank doesn't necessarily blank the whole thumbnail.
function Get-ThumbnailSample([string]$FontPath) {
  $gt = Get-FontGlyphTypeface $FontPath
  if (Test-FontHasChars $gt 'あ字') { return 'あ字' }
  if (Test-FontHasChars $gt 'Ag') { return 'Ag' }
  if (Test-FontHasChars $gt '가') { return '가' }

  return 'Ag'
}
`

`param([string]$FontPath, [string]$Position, [string]$OutPath)
. "$PSScriptRoot\font-preview-lib.ps1"

$blocks = Get-FontBlocks $FontPath
$idx = [Math]::Max(0, [Math]::Min([int]$Position, $blocks.Count - 1))
$block = $blocks[$idx]

$pfc = New-Object System.Drawing.Text.PrivateFontCollection
$pfc.AddFontFile($FontPath)
$family = $pfc.Families[0]

$bmp = New-Object System.Drawing.Bitmap(900, 360)
$g = [System.Drawing.Graphics]::FromImage($bmp)
$g.Clear([System.Drawing.Color]::White)
$g.TextRenderingHint = [System.Drawing.Text.TextRenderingHint]::AntiAlias
$sampleFont = New-Object System.Drawing.Font($family, $block.Size, [System.Drawing.FontStyle]::Regular)
$g.DrawString($block.Text, $sampleFont, [System.Drawing.Brushes]::Black, 20, 20)
$labelFont = New-Object System.Drawing.Font('Segoe UI', 14)
$g.DrawString($family.Name, $labelFont, [System.Drawing.Brushes]::Gray, 20, 320)
$bmp.Save($OutPath, [System.Drawing.Imaging.ImageFormat]::Png)
`
`
param([string]$FontPath, [string]$OutPath)
. "$PSScriptRoot\font-preview-lib.ps1"

$sample = Get-ThumbnailSample $FontPath

$pfc = New-Object System.Drawing.Text.PrivateFontCollection
$pfc.AddFontFile($FontPath)
$family = $pfc.Families[0]

$bmp = New-Object System.Drawing.Bitmap(400, 400)
$g = [System.Drawing.Graphics]::FromImage($bmp)
$g.Clear([System.Drawing.Color]::White)
$g.TextRenderingHint = [System.Drawing.Text.TextRenderingHint]::AntiAlias
$font = New-Object System.Drawing.Font($family, 160, [System.Drawing.FontStyle]::Regular)
$size = $g.MeasureString($sample, $font)
$x = (400 - $size.Width) / 2
$y = (400 - $size.Height) / 2
$g.DrawString($sample, $font, [System.Drawing.Brushes]::Black, $x, $y)
$bmp.Save($OutPath, [System.Drawing.Imaging.ImageFormat]::Png)

`
windows launchers

[f3d-iges.json](https://github.com/user-attachments/files/33381644/f3d-iges.json)

[f3d-step.json](https://github.com/user-attachments/files/33381645/f3d-step.json)

[quick-look-window.json](https://github.com/user-attachments/files/33381646/quick-look-window.json)

[winxmerge-compare.json](https://github.com/user-attachments/files/33381647/winxmerge-compare.json)

[winxmerge-files.json](https://github.com/user-attachments/files/33381648/winxmerge-files.json)




linux generators

[3d-model-iges.json](https://github.com/user-attachments/files/32969353/3d-model-iges.json)
[3d-model-step.json](https://github.com/user-attachments/files/32969354/3d-model-step.json)
[3d-model.json](https://github.com/user-attachments/files/32969357/3d-model.json)
[comsol-mph.json](https://github.com/user-attachments/files/32969359/comsol-mph.json)
[office-thumbnail.json](https://github.com/user-attachments/files/32969362/office-thumbnail.json)
[pdf-page.json](https://github.com/user-attachments/files/32969364/pdf-page.json)
[svg-preview.json](https://github.com/user-attachments/files/32969365/svg-preview.json)
[video-thumbnail.json](https://github.com/user-attachments/files/32969366/video-thumbnail.json)

