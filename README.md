# Now-piano
Papaja
<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ভার্চুয়াল পিয়ানো</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        .piano-container {
            perspective: 1000px;
        }
        .key {
            transition: all 0.1s ease;
            cursor: pointer;
            user-select: none;
            display: flex;
            align-items: flex-end;
            justify-content: center;
            padding-bottom: 15px;
            font-weight: bold;
            border-radius: 0 0 5px 5px;
        }
        .white-key {
            width: 60px;
            height: 200px;
            background: white;
            border: 1px solid #ccc;
            z-index: 1;
        }
        .white-key:active, .white-key.active {
            background: #e5e7eb;
            height: 195px;
            box-shadow: inset 0 5px 10px rgba(0,0,0,0.1);
        }
        .black-key {
            width: 40px;
            height: 120px;
            background: #1a1a1a;
            margin-left: -20px;
            margin-right: -20px;
            z-index: 2;
            color: white;
            font-size: 12px;
        }
        .black-key:active, .black-key.active {
            background: #333;
            height: 115px;
        }
        @media (max-width: 640px) {
            .white-key { width: 40px; height: 150px; }
            .black-key { width: 28px; height: 90px; margin-left: -14px; margin-right: -14px; }
        }
    </style>
</head>
<body class="bg-gray-900 min-h-screen flex flex-col items-center justify-center p-4">

    <div class="text-center mb-8">
        <h1 class="text-4xl font-bold text-white mb-2">মিউজিক্যাল পিয়ানো</h1>
        <p class="text-gray-400">কিবোর্ডের বাটন বা মাউস দিয়ে বাজান</p>
    </div>

    <div class="piano-container bg-gray-800 p-8 rounded-xl shadow-2xl border-t-8 border-gray-700">
        <div id="piano" class="flex">
            <!-- পিয়ানোর কীগুলো এখানে জাভাস্ক্রিপ্ট দিয়ে তৈরি হবে -->
        </div>
    </div>

    <div class="mt-10 grid grid-cols-2 gap-4 text-gray-300 text-sm max-w-md">
        <div class="bg-gray-800 p-3 rounded border border-gray-700">
            <span class="font-bold text-yellow-500">নির্দেশনা:</span> কিবোর্ডের A, S, D, F, G, H, J, K ব্যবহার করুন।
        </div>
        <div class="bg-gray-800 p-3 rounded border border-gray-700">
            <span class="font-bold text-yellow-500">সাউন্ড:</span> সিন্থেটিক অডিও জেনারেটর ব্যবহার করা হয়েছে।
        </div>
    </div>

    <script>
        const pianoContainer = document.getElementById('piano');
        const audioCtx = new (window.AudioContext || window.webkitAudioContext)();

        // নোট ম্যাপ (Key: { frequency, type, label })
        const keys = [
            { note: 'C4', freq: 261.63, key: 'a', type: 'white' },
            { note: 'C#4', freq: 277.18, key: 'w', type: 'black' },
            { note: 'D4', freq: 293.66, key: 's', type: 'white' },
            { note: 'D#4', freq: 311.13, key: 'e', type: 'black' },
            { note: 'E4', freq: 329.63, key: 'd', type: 'white' },
            { note: 'F4', freq: 349.23, key: 'f', type: 'white' },
            { note: 'F#4', freq: 369.99, key: 't', type: 'black' },
            { note: 'G4', freq: 392.00, key: 'g', type: 'white' },
            { note: 'G#4', freq: 415.30, key: 'y', type: 'black' },
            { note: 'A4', freq: 440.00, key: 'h', type: 'white' },
            { note: 'A#4', freq: 466.16, key: 'u', type: 'black' },
            { note: 'B4', freq: 493.88, key: 'j', type: 'white' },
            { note: 'C5', freq: 523.25, key: 'k', type: 'white' }
        ];

        const activeOscillators = {};

        // সাউন্ড তৈরি করার ফাংশন
        function playNote(freq, note) {
            if (activeOscillators[note]) return;

            const osc = audioCtx.createOscillator();
            const gain = audioCtx.createGain();

            osc.type = 'triangle'; // পিয়ানোর মতো নরম শব্দ পেতে
            osc.frequency.setValueAtTime(freq, audioCtx.currentTime);

            gain.gain.setValueAtTime(0.5, audioCtx.currentTime);
            gain.gain.exponentialRampToValueAtTime(0.01, audioCtx.currentTime + 1.5);

            osc.connect(gain);
            gain.connect(audioCtx.destination);

            osc.start();
            osc.stop(audioCtx.currentTime + 1.5);
            
            activeOscillators[note] = osc;
            
            setTimeout(() => {
                delete activeOscillators[note];
            }, 100);
        }

        // পিয়ানো UI তৈরি
        keys.forEach(k => {
            const keyEl = document.createElement('div');
            keyEl.className = `key ${k.type}-key text-xs uppercase`;
            keyEl.dataset.note = k.note;
            keyEl.innerHTML = `<span>${k.key}</span>`;
            
            keyEl.addEventListener('mousedown', () => {
                playNote(k.freq, k.note);
                keyEl.classList.add('active');
            });

            keyEl.addEventListener('mouseup', () => keyEl.classList.remove('active'));
            keyEl.addEventListener('mouseleave', () => keyEl.classList.remove('active'));

            // মোবাইল টাচ সাপোর্ট
            keyEl.addEventListener('touchstart', (e) => {
                e.preventDefault();
                playNote(k.freq, k.note);
                keyEl.classList.add('active');
            });
            keyEl.addEventListener('touchend', () => keyEl.classList.remove('active'));

            pianoContainer.appendChild(keyEl);
        });

        // কিবোর্ড ইভেন্ট
        window.addEventListener('keydown', (e) => {
            const pianoKey = keys.find(k => k.key === e.key.toLowerCase());
            if (pianoKey) {
                playNote(pianoKey.freq, pianoKey.note);
                const el = document.querySelector(`[data-note="${pianoKey.note}"]`);
                if (el) el.classList.add('active');
            }
        });

        window.addEventListener('keyup', (e) => {
            const pianoKey = keys.find(k => k.key === e.key.toLowerCase());
            if (pianoKey) {
                const el = document.querySelector(`[data-note="${pianoKey.note}"]`);
                if (el) el.classList.remove('active');
            }
        });

        // অডিও কন্টেক্সট আনলক (ব্রাউজার সিকিউরিটি)
        document.body.addEventListener('click', () => {
            if (audioCtx.state === 'suspended') {
                audioCtx.resume();
            }
        }, { once: true });
    </script>
</body>
</html>

