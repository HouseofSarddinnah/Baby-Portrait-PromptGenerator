# Baby-Portrait-PromptGenerator<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vinyl Art Figure Generator</title>
    <style>
        body {
            box-sizing: border-box;
            font-family: 'Arial', sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            margin: 0;
            padding: 20px;
            min-height: 100vh;
            color: #333;
        }
        
        .container {
            max-width: 800px;
            margin: 0 auto;
            background: white;
            border-radius: 20px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
            overflow: hidden;
        }
        
        .header {
            background: linear-gradient(45deg, #ff6b6b, #4ecdc4);
            padding: 30px;
            text-align: center;
            color: white;
        }
        
        .header h1 {
            margin: 0;
            font-size: 2.5rem;
            font-weight: bold;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
        }
        
        .header p {
            margin: 10px 0 0 0;
            font-size: 1.1rem;
            opacity: 0.9;
        }
        
        .brand-tagline {
            margin-top: 15px;
            font-size: 0.9rem;
            opacity: 0.8;
            font-weight: 300;
            letter-spacing: 1px;
        }
        
        .content {
            padding: 40px;
        }
        
        .generate-btn {
            display: block;
            width: 100%;
            max-width: 300px;
            margin: 0 auto 30px auto;
            padding: 15px 30px;
            background: linear-gradient(45deg, #ff6b6b, #ff8e53);
            color: white;
            border: none;
            border-radius: 50px;
            font-size: 1.2rem;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(255, 107, 107, 0.4);
        }
        
        .generate-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(255, 107, 107, 0.6);
        }
        
        .generate-btn:active {
            transform: translateY(0);
        }
        
        .result-container {
            background: #f8f9fa;
            border-radius: 15px;
            padding: 25px;
            margin-top: 20px;
            border-left: 5px solid #4ecdc4;
            min-height: 200px;
            display: none;
        }
        
        .result-container.show {
            display: block;
            animation: fadeInUp 0.5s ease;
        }
        
        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
        
        .character-title {
            font-size: 1.5rem;
            font-weight: bold;
            color: #2c3e50;
            margin-bottom: 20px;
            text-align: center;
        }
        
        .prompt-text {
            font-size: 1rem;
            line-height: 1.6;
            color: #555;
            white-space: pre-line;
        }
        
        .feature-tag {
            display: inline-block;
            background: linear-gradient(45deg, #667eea, #764ba2);
            color: white;
            padding: 4px 12px;
            border-radius: 20px;
            font-size: 0.85rem;
            margin: 2px;
        }
        
        .copy-btn {
            margin-top: 15px;
            padding: 8px 20px;
            background: #28a745;
            color: white;
            border: none;
            border-radius: 20px;
            cursor: pointer;
            font-size: 0.9rem;
            transition: background 0.3s ease;
        }
        
        .copy-btn:hover {
            background: #218838;
        }
        
        .stats {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 15px;
            margin-top: 20px;
        }
        
        .stat-card {
            background: white;
            padding: 15px;
            border-radius: 10px;
            text-align: center;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }
        
        .stat-number {
            font-size: 1.5rem;
            font-weight: bold;
            color: #ff6b6b;
        }
        
        .stat-label {
            font-size: 0.9rem;
            color: #666;
            margin-top: 5px;
        }
        
        .how-to-use {
            background: linear-gradient(135deg, #f8f9fa 0%, #e9ecef 100%);
            border-radius: 15px;
            padding: 30px;
            margin-bottom: 30px;
            border: 1px solid #dee2e6;
        }
        
        .how-to-use h2 {
            margin: 0 0 25px 0;
            color: #2c3e50;
            text-align: center;
            font-size: 1.8rem;
        }
        
        .steps {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
        }
        
        .step {
            display: flex;
            align-items: flex-start;
            gap: 15px;
            background: white;
            padding: 20px;
            border-radius: 12px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.1);
            transition: transform 0.2s ease;
        }
        
        .step:hover {
            transform: translateY(-2px);
        }
        
        .step-number {
            background: linear-gradient(45deg, #ff6b6b, #ff8e53);
            color: white;
            width: 30px;
            height: 30px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            font-size: 1.1rem;
            flex-shrink: 0;
        }
        
        .step-content h3 {
            margin: 0 0 8px 0;
            color: #2c3e50;
            font-size: 1.2rem;
        }
        
        .step-content p {
            margin: 0;
            color: #666;
            line-height: 1.5;
            font-size: 0.95rem;
        }
        
        @keyframes slideIn {
            from {
                transform: translateX(100%);
                opacity: 0;
            }
            to {
                transform: translateX(0);
                opacity: 1;
            }
        }

        .premium-example {
            background: linear-gradient(135deg, #2c3e50 0%, #34495e 100%);
            border-radius: 15px;
            padding: 30px;
            margin-bottom: 30px;
            color: white;
            border: 2px solid #f39c12;
            box-shadow: 0 10px 30px rgba(243, 156, 18, 0.3);
        }

        .premium-example h2 {
            margin: 0 0 25px 0;
            text-align: center;
            font-size: 1.8rem;
            color: #f39c12;
        }

        .example-content {
            background: rgba(255, 255, 255, 0.1);
            border-radius: 12px;
            padding: 25px;
            backdrop-filter: blur(10px);
        }

        .example-title {
            font-size: 1.3rem;
            font-weight: bold;
            color: #f39c12;
            margin-bottom: 15px;
            text-align: center;
        }

        .example-prompt {
            font-size: 0.95rem;
            line-height: 1.6;
            color: #ecf0f1;
            white-space: pre-line;
            font-family: 'Courier New', monospace;
            background: rgba(0, 0, 0, 0.3);
            padding: 20px;
            border-radius: 8px;
            border-left: 4px solid #f39c12;
        }

        .copy-example-btn {
            margin-top: 15px;
            padding: 10px 25px;
            background: linear-gradient(45deg, #f39c12, #e67e22);
            color: white;
            border: none;
            border-radius: 25px;
            cursor: pointer;
            font-size: 1rem;
            font-weight: bold;
            transition: all 0.3s ease;
            display: block;
            margin-left: auto;
            margin-right: auto;
            box-shadow: 0 4px 15px rgba(243, 156, 18, 0.4);
        }

        .copy-example-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(243, 156, 18, 0.6);
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>🎨 VinylGen Pro</h1>
            <p>Professional Vinyl Art Figure Prompt Generator</p>
            <div class="brand-tagline">Powered by Creative AI • Generate • Copy • Create</div>
        </div>
        
        <div class="content">
            <div class="how-to-use">
                <h2>🚀 How to Use VinylGen Pro</h2>
                <div class="steps">
                    <div class="step">
                        <span class="step-number">1</span>
                        <div class="step-content">
                            <h3>Generate</h3>
                            <p>Click the button below to create a unique vinyl art figure description</p>
                        </div>
                    </div>
                    <div class="step">
                        <span class="step-number">2</span>
                        <div class="step-content">
                            <h3>Copy</h3>
                            <p>Use the copy button to grab the complete prompt description</p>
                        </div>
                    </div>
                    <div class="step">
                        <span class="step-number">3</span>
                        <div class="step-content">
                            <h3>Create</h3>
                            <p>Paste into your AI art generator (Midjourney, DALL-E, Stable Diffusion, etc.)</p>
                        </div>
                    </div>
                </div>
            </div>

            <div class="premium-example">
                <h2>🏆 Premium Example Output</h2>
                <div class="example-content">
                    <div class="example-title">✨ Retro Hip-Hop: TRUST THE PROCESS ✨</div>
                    <div class="example-prompt">3D collectible plush bear mascot styled as "Retro Hip-Hop".  
Outfit: vintage leather jacket, baggy retro track pants, classic Adidas shell toes.  
Jewelry: chunky gold ring and chain.  
Accessories: cassette player bag.  
Eyewear: retro round John Lennon glasses.  
Pose: confident hip-hop stance with arms slightly crossed.  
Graffiti-style bold text: "TRUST THE PROCESS" below character.  
Style: soft plush mascot with fuzzy stitched fabric, squishy stuffed toy feel, designer vinyl-toy proportions (oversized head, short limbs).  
Texture: detailed fabric weave, stitched seams, glowing neon paint splatter highlights.  
Cohesive outfit coordination in retro hip-hop palette (earthy tones with pops of neon).  
Rendering: pop surrealism, toy drop studio render, hyper-detailed, 4k resolution.  
Background: urban graffiti mural wall, soft depth-of-field focus.</div>
                    <button class="copy-example-btn" onclick="copyExample()">📋 Copy Premium Example</button>
                </div>
            </div>
            
            <div style="text-align: center; margin-bottom: 30px;">
                <p style="font-size: 1.1rem; color: #2c3e50; margin-bottom: 15px;">Choose your style:</p>
                <button class="toggle-btn vinyl" onclick="setStyle('vinyl')" style="margin: 0 10px 15px 0; padding: 12px 20px; font-size: 1rem; cursor: pointer; border: none; border-radius: 25px; background: #222; color: #fff; transition: all 0.3s ease;">
                    Vinyl Toy Mode 💎
                </button>
                <button class="toggle-btn plush" onclick="setStyle('plush')" style="margin: 0 0 15px 10px; padding: 12px 20px; font-size: 1rem; cursor: pointer; border: none; border-radius: 25px; background: #ff69b4; color: #fff; transition: all 0.3s ease;">
                    Plush Mascot Mode 🧸
                </button>
            </div>
            
            <button class="generate-btn" onclick="generateCharacter()">
                ✨ Generate Bear ✨
            </button>
            
            <div class="result-container" id="resultContainer">
                <div class="character-title" id="characterTitle"></div>
                <div class="prompt-text" id="promptText"></div>
                <button class="copy-btn" onclick="copyToClipboard()">📋 Copy Description</button>
            </div>
            
            <div class="stats">
                <div class="stat-card">
                    <div class="stat-number" id="generatedCount">0</div>
                    <div class="stat-label">Characters Generated</div>
                </div>
                <div class="stat-card">
                    <div class="stat-number" id="uniqueCombos">10,000,000+</div>
                    <div class="stat-label">Possible Combinations</div>
                </div>
            </div>
        </div>
    </div>

    <script>
        // Smart Bear Stylist System - Coordinated Fashion Categories
        const CHARACTERS = [ 
            "anthropomorphic teddy bear",
            "plush bear mascot",
            "toy bear character"
        ];

        const TOPS = {
            streetwear: ["oversized graffiti hoodie", "baggy logo t-shirt", "color-blocked windbreaker"],
            luxury: ["silk varsity jacket", "tailored blazer", "velvet bomber jacket"],
            retro: ["denim vest with patches", "striped rugby shirt", "old-school leather jacket"]
        };

        const BOTTOMS = {
            streetwear: ["cargo pants", "ripped baggy jeans", "track pants with stripes"],
            luxury: ["slim-fit tailored trousers", "designer sweatpants", "polished leather pants"],
            retro: ["acid-wash jeans", "wide-leg corduroy pants", "retro tracksuit bottoms"]
        };

        const JEWELRY = {
            streetwear: ["gold rope chain", "diamond grillz", "oversized hoop earrings"],
            luxury: ["platinum Cuban link chain", "diamond watch", "gold medallion"],
            retro: ["silver chain", "thick gold bracelet", "retro chunky ring"]
        };

        const SHOES = {
            streetwear: ["chunky sneakers", "graffiti-painted high tops", "street skater shoes"],
            luxury: ["designer loafers", "luxury branded sneakers", "polished leather boots"],
            retro: ["retro Jordans", "classic Adidas shell toes", "high-top Converse"]
        };

        const ACCESSORIES = {
            streetwear: ["spray can backpack", "snapback cap", "graffiti duffle bag"],
            luxury: ["Gucci duffle bag", "leather briefcase with money stacks", "Versace belt bag"],
            retro: ["cassette player bag", "retro fanny pack", "boombox accessory"]
        };

        // Eyewear Category for Complete Styling
        const EYEWEAR = {
            streetwear: ["mirrored aviator sunglasses", "wraparound neon sports shades", "clear lens fashion glasses"],
            luxury: ["designer square sunglasses", "gold-rimmed round glasses", "sleek black luxury shades"],
            retro: ["tinted aviators", "retro round John Lennon glasses", "chunky 90s wraparound shades"]
        };

        // Style Archetypes for Coordinated Looks
        const STYLES = {
            "Streetwear King": {
                tops: TOPS.streetwear,
                bottoms: BOTTOMS.streetwear,
                jewelry: JEWELRY.streetwear,
                shoes: SHOES.streetwear,
                accessories: ACCESSORIES.streetwear,
                eyewear: EYEWEAR.streetwear
            },
            "Luxury Hustler": {
                tops: TOPS.luxury,
                bottoms: BOTTOMS.luxury,
                jewelry: JEWELRY.luxury,
                shoes: SHOES.luxury,
                accessories: ACCESSORIES.luxury,
                eyewear: EYEWEAR.luxury
            },
            "Retro Hip-Hop": {
                tops: TOPS.retro,
                bottoms: BOTTOMS.retro,
                jewelry: JEWELRY.retro,
                shoes: SHOES.retro,
                accessories: ACCESSORIES.retro,
                eyewear: EYEWEAR.retro
            }
        };

        const POSES = [
            "standing with arms crossed",
            "posing confidently with attitude",
            "pointing at viewer",
            "hands in pockets"
        ];

        const BACKGROUNDS = [
            "transparent background, sticker style",
            "urban graffiti wall backdrop",
            "simple white studio background"
        ];

        const TEXTS = [
            "TRUST THE PROCESS",
            "BORN TO FLEX",
            "HUSTLE MODE",
            "STAY FRESH"
        ];

        let generatedCount = 0;
        let currentPrompt = '';
        let currentStyle = "plush"; // default

        function randomChoice(array) {
            return array[Math.floor(Math.random() * array.length)];
        }

        function setStyle(style) {
            currentStyle = style;
            
            // Update button styles to show active state
            const vinylBtn = document.querySelector('.toggle-btn.vinyl');
            const plushBtn = document.querySelector('.toggle-btn.plush');
            
            if (style === 'vinyl') {
                vinylBtn.style.background = '#444';
                vinylBtn.style.transform = 'scale(1.05)';
                plushBtn.style.background = '#ff69b4';
                plushBtn.style.transform = 'scale(1)';
            } else {
                plushBtn.style.background = '#ff1493';
                plushBtn.style.transform = 'scale(1.05)';
                vinylBtn.style.background = '#222';
                vinylBtn.style.transform = 'scale(1)';
            }
            
            // Show a subtle notification
            const notification = document.createElement('div');
            notification.textContent = `Switched to ${style === 'vinyl' ? 'Vinyl Toy Mode 💎' : 'Plush Mascot Mode 🧸'}`;
            notification.style.cssText = `
                position: fixed;
                top: 20px;
                right: 20px;
                background: ${style === 'vinyl' ? '#222' : '#ff69b4'};
                color: white;
                padding: 10px 20px;
                border-radius: 25px;
                font-size: 0.9rem;
                z-index: 1000;
                animation: slideIn 0.3s ease;
            `;
            
            document.body.appendChild(notification);
            setTimeout(() => {
                notification.remove();
            }, 2000);
        }

        function generateCharacter() {
            const character = randomChoice(CHARACTERS);
            
            // Smart styling: Pick a cohesive style archetype
            const styleName = randomChoice(Object.keys(STYLES));
            const style = STYLES[styleName];
            
            // Generate coordinated outfit from the same style category
            const outfit = {
                tops: randomChoice(style.tops),
                bottoms: randomChoice(style.bottoms),
                jewelry: randomChoice(style.jewelry),
                shoes: randomChoice(style.shoes),
                accessories: randomChoice(style.accessories),
                eyewear: randomChoice(style.eyewear)
            };
            
            const pose = randomChoice(POSES);
            const background = randomChoice(BACKGROUNDS);
            const text = randomChoice(TEXTS);

            let stylePrompt = "";

            if (currentStyle === "vinyl") {
                stylePrompt = "vinyl toy design, glossy hard plastic texture, collectible figure, pop surrealism, cohesive fashion coordination, 4k render";
            } else {
                stylePrompt = "soft plush mascot, fuzzy fabric fur texture, squishy stuffed animal look, cohesive urban hip-hop fashion, matching outfit coordination, high detail, 4k render";
            }

            const prompt = `3D collectible ${character} styled as "${styleName}".
Outfit: ${outfit.tops}, ${outfit.bottoms}, ${outfit.shoes}.
Jewelry: ${outfit.jewelry}.
Accessories: ${outfit.accessories}.
Eyewear: ${outfit.eyewear}.
Pose: ${pose}.
Graffiti-style bold text: "${text}" below character.
Style: ${stylePrompt}.
Texture: detailed fabric weave, stitched seams, glowing neon paint splatter highlights.
Cohesive outfit coordination in ${styleName.toLowerCase()} palette (earthy tones with pops of neon).
Rendering: pop surrealism, toy drop studio render, hyper-detailed, 4k resolution.
Background: ${background}.`;

            currentPrompt = prompt;

            document.getElementById('characterTitle').textContent = `✨ ${styleName}: ${text} ✨`;
            document.getElementById('promptText').textContent = currentPrompt;
            document.getElementById('resultContainer').classList.add('show');
            
            generatedCount++;
            document.getElementById('generatedCount').textContent = generatedCount;
        }

        function copyToClipboard() {
            const btn = document.querySelector('.copy-btn');
            const originalText = btn.textContent;
            
            // Try modern clipboard API first
            if (navigator.clipboard && window.isSecureContext) {
                navigator.clipboard.writeText(currentPrompt).then(() => {
                    btn.textContent = '✅ Copied!';
                    btn.style.background = '#28a745';
                    
                    setTimeout(() => {
                        btn.textContent = originalText;
                        btn.style.background = '#28a745';
                    }, 2000);
                }).catch(() => {
                    fallbackCopy();
                });
            } else {
                fallbackCopy();
            }
            
            function fallbackCopy() {
                // Fallback method for older browsers
                const textArea = document.createElement('textarea');
                textArea.value = currentPrompt;
                textArea.style.position = 'fixed';
                textArea.style.left = '-999999px';
                textArea.style.top = '-999999px';
                document.body.appendChild(textArea);
                textArea.focus();
                textArea.select();
                
                try {
                    document.execCommand('copy');
                    btn.textContent = '✅ Copied!';
                    btn.style.background = '#28a745';
                    
                    setTimeout(() => {
                        btn.textContent = originalText;
                        btn.style.background = '#28a745';
                    }, 2000);
                } catch (err) {
                    btn.textContent = '❌ Copy failed';
                    btn.style.background = '#dc3545';
                    
                    setTimeout(() => {
                        btn.textContent = originalText;
                        btn.style.background = '#28a745';
                    }, 2000);
                }
                
                document.body.removeChild(textArea);
            }
        }

        // Generate initial character on page load (like running the Python script)
        window.addEventListener('load', () => {
            setTimeout(generateCharacter, 500);
        });

        // Auto-generate on page load - equivalent to "if __name__ == "__main__": print(generate_prompt())"
        document.addEventListener('DOMContentLoaded', () => {
            generateCharacter();
        });

        function copyExample() {
            const examplePrompt = `3D collectible plush bear mascot styled as "Retro Hip-Hop".  
Outfit: vintage leather jacket, baggy retro track pants, classic Adidas shell toes.  
Jewelry: chunky gold ring and chain.  
Accessories: cassette player bag.  
Eyewear: retro round John Lennon glasses.  
Pose: confident hip-hop stance with arms slightly crossed.  
Graffiti-style bold text: "TRUST THE PROCESS" below character.  
Style: soft plush mascot with fuzzy stitched fabric, squishy stuffed toy feel, designer vinyl-toy proportions (oversized head, short limbs).  
Texture: detailed fabric weave, stitched seams, glowing neon paint splatter highlights.  
Cohesive outfit coordination in retro hip-hop palette (earthy tones with pops of neon).  
Rendering: pop surrealism, toy drop studio render, hyper-detailed, 4k resolution.  
Background: urban graffiti mural wall, soft depth-of-field focus.`;

            const btn = document.querySelector('.copy-example-btn');
            const originalText = btn.textContent;
            
            // Try modern clipboard API first
            if (navigator.clipboard && window.isSecureContext) {
                navigator.clipboard.writeText(examplePrompt).then(() => {
                    btn.textContent = '✅ Premium Example Copied!';
                    btn.style.background = 'linear-gradient(45deg, #27ae60, #2ecc71)';
                    
                    setTimeout(() => {
                        btn.textContent = originalText;
                        btn.style.background = 'linear-gradient(45deg, #f39c12, #e67e22)';
                    }, 2000);
                }).catch(() => {
                    fallbackCopyExample();
                });
            } else {
                fallbackCopyExample();
            }
            
            function fallbackCopyExample() {
                // Fallback method for older browsers
                const textArea = document.createElement('textarea');
                textArea.value = examplePrompt;
                textArea.style.position = 'fixed';
                textArea.style.left = '-999999px';
                textArea.style.top = '-999999px';
                document.body.appendChild(textArea);
                textArea.focus();
                textArea.select();
                
                try {
                    document.execCommand('copy');
                    btn.textContent = '✅ Premium Example Copied!';
                    btn.style.background = 'linear-gradient(45deg, #27ae60, #2ecc71)';
                    
                    setTimeout(() => {
                        btn.textContent = originalText;
                        btn.style.background = 'linear-gradient(45deg, #f39c12, #e67e22)';
                    }, 2000);
                } catch (err) {
                    btn.textContent = '❌ Copy failed';
                    btn.style.background = 'linear-gradient(45deg, #e74c3c, #c0392b)';
                    
                    setTimeout(() => {
                        btn.textContent = originalText;
                        btn.style.background = 'linear-gradient(45deg, #f39c12, #e67e22)';
                    }, 2000);
                }
                
                document.body.removeChild(textArea);
            }
        }
    </script>
<script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9884dd7d6118ab42',t:'MTc1OTQxNTA4NS4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
