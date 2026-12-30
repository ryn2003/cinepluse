# cinepluse
cine pluse a movie ratting<!DOCTYPE html>
<html lang="en" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CinePulse - Pulse of Cinema & Reviews</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontSize: {'xs': ['14px', '20px'],'sm': ['16px', '24px'],'base': ['18px', '28px'],'lg': ['20px', '28px'],'xl': ['22px', '30px'],'2xl': ['26px', '34px'],'3xl': ['32px', '38px'],'4xl': ['38px', '42px'],'5xl': ['50px', '54px'],'6xl': ['62px', '66px']},
                    colors: {
                        gold: '#F59E0B',
                        darkBg: '#0B0F19',
                        cardBg: '#1E293B',
                        accent: '#6366F1'
                    },
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    }
                }
            }
        }
    </script>
    <!-- FontAwesome for Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Google Font Inter -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        body {
            font-size: 18px;
            font-family: 'Inter', sans-serif;
            background-color: #070a12;
            color: #f1f5f9;
        }
        .glass-panel {
            background: rgba(15, 23, 42, 0.75);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            border: 1px solid rgba(255, 255, 255, 0.08);
        }
        .glass-card {
            background: rgba(30, 41, 59, 0.6);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.05);
        }
        .custom-scrollbar::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        .custom-scrollbar::-webkit-scrollbar-track {
            background: #0f172a;
        }
        .custom-scrollbar::-webkit-scrollbar-thumb {
            background: #334155;
            border-radius: 4px;
        }
        .custom-scrollbar::-webkit-scrollbar-thumb:hover {
            background: #475569;
        }
        .star-rating i {
            cursor: pointer;
            transition: color 0.2s ease, transform 0.15s ease;
        }
        .star-rating i:hover {
            transform: scale(1.2);
        }
    </style>
</head>
<body class="min-h-screen flex flex-col custom-scrollbar selection:bg-amber-500 selection:text-black">

    <!-- Header / Navbar -->
    <header class="sticky top-0 z-30 glass-panel border-b border-slate-800/80 shadow-2xl">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-4">
            <!-- Brand Logo & Tagline -->
            <div class="flex items-center gap-3 cursor-pointer" onclick="switchTab('all')">
                <div class="w-10 h-10 rounded-xl bg-gradient-to-tr from-amber-500 via-rose-500 to-purple-600 flex items-center justify-center text-white shadow-lg shadow-amber-500/20">
                    <i class="fa-solid fa-heart-pulse text-xl animate-pulse"></i>
                </div>
                <div>
                    <span class="text-2xl font-black tracking-tight bg-gradient-to-r from-amber-400 via-rose-400 to-purple-400 bg-clip-text text-transparent">
                        CinePulse
                    </span>
                    <span class="hidden sm:block text-[12px] uppercase font-bold tracking-widest text-slate-400 -mt-1">Pulse of Cinema & Reviews</span>
                </div>
            </div>

            <!-- Navigation Tabs (Desktop) -->
            <nav class="hidden md:flex items-center gap-1 bg-slate-900/60 p-1 rounded-xl border border-slate-800">
                <button id="nav-all" onclick="switchTab('all')" class="px-4 py-2 rounded-lg text-sm font-semibold transition-all duration-200 bg-amber-500 text-slate-950 shadow-md">
                    <i class="fa-solid fa-compass mr-2"></i>Explore
                </button>
                <button id="nav-watchlist" onclick="switchTab('watchlist')" class="px-4 py-2 rounded-lg text-sm font-medium text-slate-300 hover:text-white hover:bg-slate-800/60 transition-all duration-200">
                    <i class="fa-solid fa-bookmark mr-2 text-amber-500"></i>Watchlist
                    <span id="watchlist-badge" class="ml-2 px-1.5 py-0.5 text-xs bg-slate-800 text-amber-400 rounded-full font-bold">0</span>
                </button>
                <button id="nav-favorites" onclick="switchTab('favorites')" class="px-4 py-2 rounded-lg text-sm font-medium text-slate-300 hover:text-white hover:bg-slate-800/60 transition-all duration-200">
                    <i class="fa-solid fa-heart mr-2 text-rose-500"></i>Favorites
                    <span id="favorites-badge" class="ml-2 px-1.5 py-0.5 text-xs bg-slate-800 text-rose-400 rounded-full font-bold">0</span>
                </button>
            </nav>

            <!-- Action Buttons -->
            <div class="flex items-center gap-3">
                <button onclick="openAddMovieModal()" class="flex items-center gap-2 bg-gradient-to-r from-amber-500 to-rose-500 hover:from-amber-400 hover:to-rose-400 text-slate-950 font-extrabold px-4 py-2 rounded-xl transition-all shadow-lg shadow-amber-500/20 active:scale-95 text-xs sm:text-sm">
                    <i class="fa-solid fa-plus"></i>
                    <span class="hidden sm:inline">Add Movie</span>
                </button>
            </div>
        </div>

        <!-- Mobile Nav Bar -->
        <div class="md:hidden flex border-t border-slate-800/80 bg-slate-950/90 px-2 py-1 justify-around text-xs">
            <button id="mobile-nav-all" onclick="switchTab('all')" class="flex flex-col items-center p-2 text-amber-400 font-medium">
                <i class="fa-solid fa-compass text-base mb-1"></i>Explore
            </button>
            <button id="mobile-nav-watchlist" onclick="switchTab('watchlist')" class="flex flex-col items-center p-2 text-slate-400 hover:text-white">
                <i class="fa-solid fa-bookmark text-base mb-1"></i>Watchlist
            </button>
            <button id="mobile-nav-favorites" onclick="switchTab('favorites')" class="flex flex-col items-center p-2 text-slate-400 hover:text-white">
                <i class="fa-solid fa-heart text-base mb-1"></i>Favorites
            </button>
        </div>
    </header>

    <!-- Main Content Container -->
    <main class="flex-grow max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-8">
        <!-- Project details -->
        <section aria-label="Project details" class="grid gap-6 md:grid-cols-3 pb-6 mb-8 border-b border-slate-800">
            <div class="flex items-start gap-4">
                <img src="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/2wBDAAMCAgMCAgMDAwMEAwMEBQgFBQQEBQoHBwYIDAoMDAsKCwsNDhIQDQ4RDgsLEBYQERMUFRUVDA8XGBYUGBIUFRT/2wBDAQMEBAUEBQkFBQkUDQsNFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBT/wAARCACsAKwDASIAAhEBAxEB/8QAHwAAAQUBAQEBAQEAAAAAAAAAAAECAwQFBgcICQoL/8QAtRAAAgEDAwIEAwUFBAQAAAF9AQIDAAQRBRIhMUEGE1FhByJxFDKBkaEII0KxwRVS0fAkM2JyggkKFhcYGRolJicoKSo0NTY3ODk6Q0RFRkdISUpTVFVWV1hZWmNkZWZnaGlqc3R1dnd4eXqDhIWGh4iJipKTlJWWl5iZmqKjpKWmp6ipqrKztLW2t7i5usLDxMXGx8jJytLT1NXW19jZ2uHi4+Tl5ufo6erx8vP09fb3+Pn6/8QAHwEAAwEBAQEBAQEBAQAAAAAAAAECAwQFBgcICQoL/8QAtREAAgECBAQDBAcFBAQAAQJ3AAECAxEEBSExBhJBUQdhcRMiMoEIFEKRobHBCSMzUvAVYnLRChYkNOEl8RcYGRomJygpKjU2Nzg5OkNERUZHSElKU1RVVldYWVpjZGVmZ2hpanN0dXZ3eHl6goOEhYaHiImKkpOUlZaXmJmaoqOkpaanqKmqsrO0tba3uLm6wsPExcbHyMnK0tPU1dbX2Nna4uPk5ebn6Onq8vP09fb3+Pn6/9oADAMBAAIRAxEAPwD9OOAcdd3X2qjPfuZPJtI/Puuydl980t/cO7pZwHbcy9HH8FbGmaZHp8JVeZjy8nc0EWM6DwuLj95qMv2qQ9QOMe1atpp8FkgW3Hlr6VYU8EgED1p27IyOaB2FAwOKWkzRkUDsLRSZpaAsFFJURu4hIUMsYYDJUuM/lQImoqvFewSxq6TxOjHAZXBB/Ghb6B52hE8LSr1jDgsPwp2AsUU3cPWlyDSAWikzS0DsIabIiyLhuRTulGaAsZN54bsbwktGRIOjZ6VmzW1/pJBY/bLYdMDBWun+bGf0poXK4IwvcHvQFjDhuo7qITRnfH/GvcVMIrnH7mQCPsKqajYto9x9stlzbP8A66P096nhUXMayRyEI3IANAhvheH7Sr6i/wB+fjB7Yrd6LnvUFhaLZ2qQrwFqxkdKNxrYUdKMUmc0vApN2GMbOSCeD+lM2k5THyeuetK+S2B07+1cVq/xc8MaL440LwlNqUf9tasHa3gVgTheufSnGM56JaEuSWjOwmuIrdlEs0ce7oruAW+leP3n7SWnap4qv/C/hOz/ALc16wVnntHby2UDrgd68s+NdheaH8YpbrxN4jvWstQAPhywtYmK28q9QxHYkd6Z4H/ZY8Qav8R9M+LV1qjeHPFk5xewRjKtEv3QR33D+detTw1GnT56kumnqckqrcvZxWp6D4K+Ok3xA8YeGbWzm8nzGlS/sG4eFl45HUV49a+I9Rb9tjx9pN4+oPZrpkhtI9rCEkx9Aema+n9E+CfhjQPiPqvji0s/K13UkRLh1b5DtHUL2zXamwtjcmc2sLSnrL5Q3/nURxNOlNyhHdFSoynHlbPzy/Z+i+JXhzRdO0y/0q+vNC1W5vntZppG36U4Y7Sc8sCcVZ+H174j8OeKodQvo9Tu/HEyXRv5G3+UyqD5eB0Hav0IEMcagCFAo7COmCzg3+Z9mhEh/i8oZ/Ouj+0tP4aMnh5WS5z89Yvj98SU0XwL4itNWuLyLzbs6/BLAU+zhCdgOfXFel+Dv257i8sfA8t1ohvz4ruJIYjG+Ba7Dj5j719Sa14A0LXNN1CyuNNgMN+oS5VEC7x3+leI6h+xxoGm3UD+G7j+ztOsFaW00ojdsmxkEMemWrSOJwleNqsbMn2VSk7xdz2Kx+Kfhu98Rnw+dThh1xIw8lnI4Upke9dcD0ySfTivgGH4bXWkQ+I/HnxU027bxjbvgWlm5xLGD+7cEegwa9N+C37SUNvol1quv+LH1zRInWIyC2KvAW4VFGMvjoSK5quCi4+0oO5rDER2ejPrJTuXB604D0qhpuq2upRhra5inDKr4RwWVSMjcO1XgRnFeR70dJHWpXHHmg8CkHBpSKNiiOaITRMjDhgRzXDXGqyaFO9moJCGu7ZcsDnpWRf6FHeXLSsuS1MlmwOtB60DpQeTQikJyAT2pmRsBUcelOYc4J4Ncf8AEHxPc6X4e1D+w5LW51yFC8VpNMqFsdjnpVU4uo7IiUrHJ/tF/F3V/hV8NtQ8TeHNKTX5rBlNzAknzRLkZyO2a+RPCvhW9/aT+N3hL4o+EdOu9HjZCNaguSV+wvj5WTPXJ9K3/hzpHjX4ueMdXvdPka00/U5wvirQ5H3x5U/IUbp27V9o2iaV8N/CnmXc1rY2dnFulnVRECAP1Ne6qkcFB04q83+RxO9Z3lokS6Dok2n6LbJr95bazqFvktfzwqOM8Yz0qODxvbX2r/2fpsZvfKOLmQcJCOxz3rxqz8d3Xx9t769k36F8M7NiWv5D5baiFPOP7uMfjVvTp/EXxQSSw8HL/wAIt4IjQJDrbLmW/UcOMHkDrya8z2NneZ0Kat7p2/j3446F4NjmhhMmqaqMLFZ2yl1kb03DgVzejeJvip44kYPoC+D7WQAxTO4lYD1I96L7WNF+FGjWXhnwboa+KdfZt0VmSH8w9XdpTnGOuK1tQ0T4h+JrMTR+II/CMm0O0fliUL6jn0otFLRff/kK/M9xZ/B/j6NwX8fQQEjiN4QKJvD3xE021a4t/E0eruvSERAB/wAa+X/jT+0b4E8G61Z6NrXj6TxRrML7L57ZdiwD1GOte0/C28ufidplrqnw/wDiul94ciQD7GbcGRD/AHWJ5FddTDTpU1Uez8jKNaM5OFjo7H40+IPDV/8AZvHHhiXR7BRj+1ISZQ57fKK7GP4lxalPa3WmWi32ikf6ReBwJYPT931rlNb8c+K/A89ufEfh5dV8OAk3erLh2th0B8vq2eKzb74f2Hi3UYfHvw51dtO1YgtPb8+XdDHCNH/D9cVy8sJatW/I1UpR2PXLfUNI8TWssaGG6R0KOkqguQRyMHmvnz4o/AjUfB+laNe+ANEg1abRmlaz058IiGT7zP8A3yM5Ga09P1d/HGtXSfZj4K+J2lJu+yM+YrlSONvZt3t0zXa/C342Wnjm6uPDuswf2J41sgVvdHdsHH99D/ECOeKun7Si+enqupE1Cr8R8o/s7/E1Phj4u1OXUJru5ivZWbxHqc24+TIM7UiTuATjivufwt4t0rxnpcWoaPfJdW8gyD0Yf7y9R+NeKfH7wAPDo0Xxh4d0OO9n0QuosEQYmaTjLj+LBPeof2dfh/cfCC21rxJ4z1qO21jxRIs76c8gVbUc4VV/HtW2KdPFJVILXsKneL5T6PQhlBFKeahtLqG9tkmgkWaJxlXQ5BqYcCvI20Z2IOmKWkPUUtMTGj0oFLxijpU3tqMp6ndGys55wU3RoXUO20EgcDPvXwT8VpdE/aQ8UW8nh/UbvRfHFhP5GqeHY5WVbtM4DK3sOeK+v/i7pem+OPDt94Tm1waNfXifupS+wqfUHvXl37P/AOzMvw21g3Wvyp4iv7M7rHXE+VmB6hsda9XCThQg6l/eOOsnUkoI9T+FXw2074TeFU0+CTAEfmTSv1PHO5u+K+WvHHijVP2wvjZH4M8PSMnw58Nzbta1JJNomYH7vuOK7j9vv9oBfhL8MP7AsJyviXxMfstgU+8m44J9qwvhF8PLn9m79mOG3eIXPjLXSrXaK37yUSfex64BNdFOLVP6xN+9J2X+ZlOVqipLZHoq6fa/FXxSPB+mhYPh/wCHlWO9t4BtS+cfdww7AjJrpte8QXPjS8vPA3gm5/ssWAWO91WJP3Vqn/PNB0YkcZHSqOotZ/C/wVoXgvwraN/bOrxk20LcsQRmUs3tk9alPxL8C/AW68P+CtQuJ4NR1BWdDHA0hZurb2A9Setcb5p/Crv+tToi0n739eR6H4N8DaR4J08WumW+wDJeaQ7nZj1O4881p6zZy3uk39vGSZZraSNDnuVwK8I+Kf7ZXhn4faSLq1sNQ1lhIFdEtX4XPLdO1emeHPiDY/FDwLB4j8IagLiwmiMiTFcZIHK/UdK56lOrTiqrRrBwn7iZ+ddz/wAE15dPhkv/ABJ4xezv7y7lkWNYfOYBmyATX05+xD+yzffs4XfjB5tVk1PT9ZMbW24bQuOvy9q4zVP2r9b+Jmo6l4A8CaKdL8ZRs+zVdQXEeE+8V3cH8K90+AF74v1XwLY3msa8uu3odo7qZE2q7A4IH0rpxWJzFUFKu/dfQVOnhZS5aStJdT26SISxlZFV1IwVcZU/UV5L8Qfh5rXh++l8UeArsaffA+bqOmbcpqCjHC/3SOelavxV+NGnfDN9J0zyX1DxLrGRp2loDmfbjeSewArz+X9pe6s21TVYtOXVdJtXjjuYoJAWs2PBBx15rGhSqTXPFCnKMXys2NQ0rTfj74IsPFumo2leKbAM1rOCVlhdD8yuOpBwRz615L8SLDVPi94TtfiH4IgOk/FfwkSJrX7pmRfv7/XIHGfWvXPEmt23gPVbHx/pNu3/AAj+qBBqzJ0XOAhCduTzTPFuo6d4C+Jei6xHGLTS/E0fl6jNjCYx8mfTrXXCThb+vVGE1p/X3mh+zf8AHrTfj34Ei1FFS21m0Pk6ppz8mGVeGOPcjNcB8Uvh5fT/ABtbWfFNjJrvg+6tmW1uhOYl0lgvUj+LNfPXirU7n9jD9sO31ub/AEX4deLpAI1jOVd2PXH419tfGnwFN8avhPqOgaZrLaU2pJHPBfR84AIYL+PT8a2nFYarGpH4Jr7r/wCRNNupBwe6OR/ZZ+IXhS80C58H6T4mm13U9ImkMxuYjGcFjgKT94Aele8By6njkdq+G7T4h2Hgr4neC9M8Q6M3hfW9G/0a1t9Pj8watkbS8jKOPXn1r7jhk82KOTaRvUN9M1x46g6dTm6PU3oSvC3YlUEAZOTTqaucDJyadXAbsiZiBwNx7CgsQQAOO59KVgACc49TUF7gWlwWcovlNkgcqMdaSG3pc+afitqP/CaePL3QbvwtH4g+zxMtpffbhbGByOD/ALXNej/s4eEvEvgb4Uafpvi2/N9qUUkjks27yoyxKrnvgV8Wat4KtfGnxn0yaDxdqfiSO3vCY7GWJ7NJDu5Bc4BxX6C+ILj/AIR7wRezKhYW2nv8hbJ4T1717uLpRhGnTpu/NY8+nK7c30PzN+P/AIoj+NP7eOleGc/adM02ePyWHzKxBGcV9z6z4XHij45eE54pGWLwrblHjLZV9645HfFfmX+w9eTa3+2roVxfZunkubx9z8kYJx+VfqZ4Pc/8Lm8ZEtu2xptHpXoZpT9jKnRXSBy4Z+0vUfcTQdRt/FXxp162AAl8PhBuK9N4zgGvlbx/8TvG95+1f468NaNYQ3SWkUb6fJfwhY4zjLbZG4r6T+CrvP8AFH4jySkNI0sfzDqRzXf+OfhX4b+ItssWt6etwq874D5ch+rDmvJoYmOFq3kr6WO6rSdaHu9z5c+KPxa8eaD8LvDnlabod1rOpW1zFfQx+VIygKRkCul/YJuV1z9mXTdOtp5rS/trm4N2ksJTBZjkD2rutE/Y6+GGieI7bWLTTrqS+tM7FlvGkVc+qk17Fp2j2mhaZ9msoIbWFFJAhjCj9KMVXw9aj7GC1bv2FQp1KdTnbPjv4t/s93eoeLYL9vFLRXEW6PS7C0tvLaEPw5Z1+9+NfQHwY+Gt98M/AWheFk1FrqOxLSy3jDmYsSSD+dfnJ+0n+1x8T/Bfxu8U6LpetxCxsz+5jaEEx/jX25+wZ8TPEPxV+C0Ot+Jb/wC36lI5BfbjGKMXl+Mp4aMq1Tmp9EaUsZhp1JQpwtIyfjw3i/Sf2hfBni5NBW48GaHBMl/eY3MisOdormNN8VfC+w8G+JLz4faayXuvTGMR3kmHeRjgvsbn5Sc19iappkWrWpgmUMjdVYZB+o714r4y/ZF8J+LvG+n+KkdtN1O0OVW3+WM/8BHFVRxMElzaWMpUJczOg8FfDm/0f4KxeHPEOtDxJeRwvO18Ywqv/Eq49uBXMXOjt8bf2cXtbu6EErSE+co+ZPKfIA9Pu17bZ6Qtnon9nhyyCIxbz15GM1514G8JR+BvCfiHRIr0X0cayS/aB0BYE4/CuSM3J79bmzSjE+TP+Cg+mW3in9nvwn4sNqXu9JISGQnO0oAM/jivob9iH4lD4m/s9eHZ5pQ2oxR+TcxbstGOgryf9p6xivP2DNdlnXfLby7om9D5gH8q8z/4JHeILjz/ABzpLSM0JETxITkR4HP517rpRrZZKfWMjzlL2WKUejR7rDJqHw4+Nfiy00Dw0vjPULopLELphutRjkKx7fSvpXwVe6xqHh62n1yxXTtSbJltkbcF9s14B+1R4K8YzeKvC+ueB9Ri8PXCeYNS1R2CgJjjP611/wCzFa+LoND1NvEmtx6/E75tbuNw27rmvJrwVSjGtc7KXuzcT28Z4zTqauABinV5Z2MY2DnPSoL1nS2uGVgCImK56A44qZgQffsKr31qL2zuIdxUTRNFuHbIxmmtxy02Pg7UfEeteOfGFpoHjPxda2Omi+LB9PtFQjDfKu9f1r7M8fRonw31dEYuF051Qk9QE4NfOGl/so69ot1Y6BDcrLpNrdteDWZPmkO5t23B59q+oPEWmC98K6hYON6tYSR7h1J2Yr1a1WHtKfJtGxxRg7T8z8T/ANkfxE/hf9qXQdQjk8gpfzxuT0wzEEV+u2hPFp/xm1neQBqcKNGCcbuOcV+IRm1P4f8AxCnklVrTULLVXlIIwUQSZ/UV+s+seL4PFfhr4afGrS9QJ0nSIxDeWUfJuN+E5+hzX0md023TqxXxRseVgJ3lKD6M9I+GNnPpXxn+IcElr5FtMYntpc58zj5vyru/HuvXGl6LLDpk8UWrzD/RklYLu9TzXn/jzWp/BfjPw34u8oxeGbxQNUvByYi4Hljb6EkCuMtdGvfif+0v4qtfEVxcJpGiW8b6PBHlUl8xc7tw649K+UjTg5KUtkj2HOUVZGl8DvEt3L4y8Xzavq8r/ZGRZ/NQqsxP9zPUA+lfQTSrNbNKjrIpQlShyK+QvB/gn4i3nxJ8SaX4rmFtpGkpIdBnijx9qVgchsdce9e5/A+Gfw/8K0hvGlke18+QtMTuwCT3rXEU4u1SMvkRSm2+WSPx5/a8bZ+0Z40wNwJyw9K/Rb/gmbMsf7O9vKSAqs5GeB1r8x/j54xtPiB8YPFOvafkWs87xZPqpwa/QH/gmp4is/HnwU17wdDM1vdaVMjTSrx1ORX2uaQ5cshF76XPEwjisXKx6P8AEH9vXS/hx4y1LRtS0Cd4Yji2kVTulx1wKb4B/b90L4j+KLLw/pmg3EOoX8cjwLMCrfKOTgiuD/aw/Zp8W694oPjjS9ejT+y4g7OLYNsCjpt75rwv9lnw34q+JPx60/xw87x6jp++OK1az8lJcZBPoM149LCYCeGdR7pd+p1vEYn2nLbQ/R/4a+MJfFHw+ub+6u2uLkLOrGRPLbIzxg1yXwUt57H4MX97qEmJbp7gmOV/uckAZNM+IN9d+HfDqSXluLvxZqcgjsNMt/kUDOHPHsSazfjPpl2fBPh/4b6Kr22pa2ySLdI2PI2sGfP6ivnFFNprv+R6uvLZniH7Y+syaB+xrb6VJL9n/tGdt8RHMg3ZFecf8Ekty+I/GylcSbI/nz0GKi/4Kf8AxA09rjwb4I0++Fxd6TCF1O3UY8r5QAfxrf8A+CR/hu4jPj/V5oGFq7Rrayno/XNfW/wsolJq3M/zPF/iYxRXQ+kP2zLfUb/RNCt4LQalp0ku27sPtPkGYcdGqX9kzwDrPge58Tia0OmeHbsRNptg1z5xh4+bmtD9qL4D6h8cj4btLaeW3trJ2kmeKUoQeMdOtXf2cvhb4l+G8viKDXZ5J7acoto7yl/lAx+FfNOpD6pyX17fM9VRk612tF1Pc1zgZGDTqjjBAGRipK8k7GR5+bFO70hODihnxU6rVj2IZZAH2bgp7ZPX8KyJPFmljXotINxm9lHEQGQR3ya84+IHie9sPFzXqbvsulbUZAeGL8c103gjRUs9Vu7i4cXFywEgcjlA3OM186s09vX9jSVrPU9d4JQo+1k90flR/wAFGPht/wAIR+0Je6nEnk2OtqDCgGApA+bFeqf8E6fi7o+s6Jrvwm8SXoga9GdJhlGVZuefbB5r6l/bs/Z4t/jX8KLm+tbbf4n0VDLYTL1A/iHvxX48eH9d1HwN4ittSsXe01LTZumMNuU8j8TX7dg5xzbL/Yr4o/ofn1dPB13NbM/bD4a6ldXkGq/DLxq6XepWQK297LwL1DkqVU/3ePyrW+HGt3/g7W7jwj4oiRJIc/2brUmAL5OTgnsV6V4n8Dvinof7W3grStUS8TQfib4fUBJN+Cp9CP4g1es2fibQvjPZan4E8aWL6Rr+n7Wmhd/LyR9ySOTvnrgV8TiKFSlN056Pr/n6HvUpxnFM9r2pIVcorkfdYj+Rrm/iH4g07wj4K1vUtRnS0sIbSVZHAwFJXiuU0/WPEfw5RINdU6n4dgQ7tUQZaFAMKNvU9uay/iba6H+0r8HtY8OaNroshqa7FuJV2MmDycHntXLCCVRcz92+5tOV4Pl3PwzvWRtU1R1f91LezSKQOoLZFfe//BJXxPpmmeIfHmlXN0sWpamY2tLYjmUKDk180ftFfsveIv2ePENjY31zBq2l6lKIrDUbaQP5r8DDAfd59a+yv2Jf2L9b+E3inTfiD4u1uz069SIsNLinV/kYcEnPFfo2Z4jC1cv5efpp52PmcJTqxxHM11P0BmgS5jMckayRn7yMMj8R3rC16/0DwJpU+q3UNnp8dupYGONY3c/3VA659q5nxn8cdG8O3cGlackuseIb3P2KwiQ7ZjnnLgYFYjfD7/hMruLxN8SXSBLMmew0oy7UtMDLZ/vnivzaMGvi0R9RKV/dS1HfD+6n8ZpL8RvE0P2CCJHNhp8/H2VF6sSe7dfxrltC+IAvrXxF8VPEqLpnh+yiddIM5wwIyCQPcio9Z1+b463c0Nref8I98MNMw1xeSDyv7S24JVc4wAR+NfCf7b37WNt8VbpPBvhJzaeE9KPktJF8q3JHHSvcwOBliqqhay6+S7ep5uJrrDx1/pnzt8X/AB/ffFb4ma54kuubrUbgxKSeq5wtfr/+xl8On+Fv7N2hW4shHqkkLTz54L5yRmvzL/Yw/Z+T48/Fmyt71X/sLTHE14w6Fl5UZr9qo4IrLTBbw7Vihg8pAp4wowK9DijGQo0Vg6UrWMcqotzdeWtzC8L+O7fXdFe7nU2ckTlJUbjHPrXU28izwrIjiRCMhgcg14v4htL7UtF0qws28pbppGnKL6H1r0H4bxtB4VtomLSGMlQzHrX5NgcfVrV1QmtEr38z7XFYSMKPtYvW+x1w7U6mgYxTq+mPFGnrTWXByaUHBpHG5aTSk0mUtdzzbXbaxsvE99Fq2BZ6ttZGb7oKep7Vx998Vm0XxHc6hbQA6JCoSdyeXxwMCvWPGPhK18XaJcafcjZ5g4kHVT7Gvnzxr8MH8KeGpp9U1sMIji1hA+8PQjvX5dxJ9ewDlXw0bRWtz7fJY4PFtU671eltdf6/Dc9J8KfFN/FcNzfsNtip2PasvVTxx68V8Ef8FA/2RrvwlrU/xF8JacT4buVD6gkIybZjjkL3ya+v/gXDH4j1K3SS5W3h03OLLGPOz396+hdU0iz1mwmsL6FLq0nUxvBIuVZT1BFfZcFZ3iJ0Fiua6e/mfP8AE2X0I1Xh6StY/nz8FeOtb+H2uQaz4evZbG8gdX3o2A/fBA61+jPwh/bH+Hv7RFvp+g/EO0Gg+KVUJb3yNsMjgYDMw9+a8q/bH/YD1TwLqOqeNfAVubnw2x8yTR4xlrYn7xHqK+HzG8E4Uh4rtDx/A6H+dfvUqeFzqlGpF+9+R+a81XBS5J7H7baBqPxN8Eq9lLHafEfSXO6O8imUGKLsCo6kCqth8YPg/wCM9Vv4ma6s9ShIhuovszwhGPBA4wfqK/Jr4e/tIfEj4X3ay+G/FNxZseGFwxlUj0wa+vfh3/wUn0PWrK2svHngSFblMCXVo4AolPdiMcGvl8VktejK6V/TT8D1KONpz+LRH2Iv7Onwia3kM1nDcxTES/6Ve+ZgnnK7j8v4UupfDX4V+CNIv9RuGljtdoabbeNKQB0wMmvBNQ+LXwC8fpbXHh/W5v8ARn8y9jMzJ5a9e/Xv0qLxD+2D+z34KBm0CKbxNeRDAhbcVLDsQeteXHCYqdo2k/I6nWpQu9D2jwr8cvCutiK1+G2gza/eAkb7m3aILj/bYcV5/wDGf4ieGvB+r2+vfF3xUsaoS+m+EbKTdtfvvYdfxr49+Mn/AAUQ8dePFFl4R02LwJopBSaCG3AeYdjvA4r5b1nWr/xFfvdatfTX90TuaW4cvj6Z6V9Dg8hlUalUfL+L+886vmCScY6n0L+0p+2b4i+Mtz/ZOiRf8I54OgGyKwtjs3j1JFeH/D7wDrHxS8Y2Hhfw9bNe6rfvhQBwF/iJPbFXPhj8KfE3xg8RxaJ4W0uTUbiRgshX7kQ/vbunFfrh+yL+xrpP7Omlfbb6ZNX8UXCgyXhXBiz1UV6+LxmFymi6NNXl0/zOPD0KuNneexd+EXwQ0v8AZl+D9vZ2VsF1S4Cf2pfqMszE9P6VS1P4g61pXim+0W1LQ213GDCSciPI5wfevovVYoZbOdbko0JQnbJ0HvXyFfeIbe08cxXDf6dpNpKQnYnnnnviv5Y43xtaNanUdRrmevoftXDGFo1ITpOnzcqv/ken+EfiQNISPQryH7VfHKxADJGe9ex+FNMl0vRIIZn3SZLsfXPauV8D+EdDvLlPEtlGksk6/JnnZXoWMEYHy19DkGHqqn7SvK/b0PFzfEUpVHGjC3f1JAQcYp1NXtTq+wPnyNl469aCCq460IwYCnEYpNvYdtLEfGQCOTXzx+0Z4Z1WWaPVYg8thbKzvGOQgHXjvX0ScENgZPeqmpaZBqtm9vcxiWJxhlI614mcZbDM8O6NTY9TLcbLL6yrQPzv8H/FW68Na7puuwu66bqMjJaSMNpiKn5gw96+0vh18Y9O8bxRw7kt73HMZbhvfNfPXx++AV3YteXdgfNsm5gWNMC2z1wBXgtrrmqfDLVPD0NpJNfopb7Xb8gSN/Dl+1eHl+Dp4OPssA7SW8e57WMrzxsva4nVPaXY/UKVIbmIo4WSNhhlYZVh9O9fIv7S/wDwT48K/FSwvNV8KRJ4e8SsTIZEHyzH0x2qx8Lv2ldaXzotYsCWtyPtELnCwKfu4bvXvnh/4xeHvEixCC88mR/4XXbivpMu4hlh56vkmnt0Pn8Zk7krtc0X1R8Jfswf8E9Z9B1zW9Z+LGngWGmgvbQBsiZQCSxrwr9p347fD/xhNd+GPAfgWHSLK1lMLawCCbkg4xjtX7GXyW2s6bc2xuI3huIHibD5+8MV+Y7/APBLvxVd/FKWEawln4Te9N39vGCwXduKbffpX6Jgc5hXqutjJ7LRX0PlcVgZxpqnQj1PD/Dn7GHjrXfCGieIbdYrGx1Y4h3SiPd9fWsH4ifBXxZ+zF4z0a78WaNBJaXLB7ZQwIugOSK+p/27vhn8UdK1jw9ZeFLS6/4QLTUijsI7R2ysoAyxx6nmvXPGP7Leu/tMfsweELfxfM1p8QNKhL21w5OV44U/UAV6/wDa0YKE5SThJ690un/BONYSbulF8yRwfwP8V/Ab9qvTJ/B8nhCHwb4ruoStvaA7i5AOXB/DNef+Gf8Aglv4pvPiLqGn6rqos/C9tLuj1EDJukz93Hb0r279i39hGX4K+Ih438aXkT+JIg0dnbBhi3U8E575r6/1vxvo/h4lbu+RXOTsVt2a+ZxmdxyypP6vU9x99dT1sPl8sUlzw945v4OfAXwf8DdCXTPCulR2SMB5s7cu57nPXmu31jXrPQbGS7vJ0it4xlix5/Ad68W8c/tO6ZpNm66ai3e47TIrcx/UV83fGH41ahrdrDHYXbamzEG5uozgaee2F/jzXwU80q5jVccKuZ9W9LeZ9PDLVhYqWJfKu27Z6n8ef2hFvNIuobNStgh2MIm/eSE9DgcivE/Adj4iurpba5nOpxTkGOML/qA3TnvWN8P/AAzq3inxTJeXNnIl7CAFvDlk1AH1T+HFfbvwd+EEHhaytr68jU3XLJCRny8/zr5nNMAsZUWEvzye77H0OCxzwMHXiuVdF3Ou+FnhV/CPhW0spmJlA3HJ6ZrsCc8DrShOBnrTtvOa+2weGhhKMKMfsqx8jiK88RVdaW7d2CdqdmgdKjLAH7wH1NdhzszfDd19r0qJm/1g+8O4rUPzLjoTXMwTHRdWP/PvcfdHYV0wIYBwaBXHCjFA6etBOKCireWUN5G0MyK6OMEMMg14x8SP2fdD1TQr+KCRLG2nPmTrt+Z2HIw3bmvbm5b2rg/jNbX1z4Evv7O3eehDKo6tivDzWjBYeVe3vRV0engKlT28aSlZNpHxf8QdD8Q6XpFtYLYNdxO2GQfI0wX7rZ74rifij4s8ReAvD+k6vBqMmq3Ejot4kcOwonoB7DvX0DqXifV/EGlaWuoWiTSxsBFOn3jjrkV7BbeDfCHjvRYLi809XnVApZosDPfivzzKMwqY+TpP30ndq1r+Vz7TMaEcJGNRqzel1qkfKmr/ABXuPh/4L/4TjRNZl1ywuBEJ9JL/AD25P3j+FdBof7Wur6lrFjZw35NtqUPmWFy/EUmBl1LdARXsl1+y94DgklleKaGKYFTb7CUIPXiudv8A9jTw1d+HJ/DkOqSW3hkv5lvbrGRJbMeTh+oBr7l4TDSh7tFxb/vPQ+Y+sTlL3pppeRyngj9qG+8dya6qahH9m0lwkgkj35bOOB9aw9a/aq8fHxzp3hHQdNTVdWvcvGN2zCDqfbiuq0L9ikeBZNQbQ9fSf7bty7Y/dhemR3rd079kmzs/EkHiuXXmtfEaIUWWMZCduMVwUKN8TKM4twS2v1OurWpOhH2bSk32PE/EP7Uur6p8T9N8KagktpEyt9tkLkFSvXHriqMXiZbzxEuqWmvXOq+HG3rFLPGVYuP4cH3r6Cl/ZB8NarrFlrOs6i2o65bOWS8WPbnJ6Ed679/g54VdvLvrdZViAAWKHao/AcUsZQ52o0cNbz5goYn2a/e1brsonxLa6DqGo6/aXy6RLZQaj5iahdliyQr0UgdOa9L+G3wQ08X+kWEpazWJ2aDUJRlXyeQwPX8a9s+J9hFpOi2miaBpQOms4aeRhjoemaxYrrVfHXiDTdCNmunWibTH5Rzt2+pHrXxuJx+Jp4yGG9pZOyslv8z6OjRo1cM6yp23fM3t8j23wZ8NNH8IoXtoElnkAzKV6+49K7GOMIuAMVFYwm3tYos5KIEP4VPj5sk81+s4TDRowTtqfnFWrKpNuTuONH8NKORz1oIru6nOhjNjnPTrXC+I9Zlg1aZI0aRB3XpXWa5qa6dZswG6RvlAHWsqwsmtbVEkjErH5ix680xMsXNst1EyP2+6f7tVrHVZNHKw3oLRMcLLV7G6KUnrHytMkRbmxDyKGY8c0E2NiGWOSMNGwZTyMGnnkehrgtXupdAO6ycxk9c810XhjUJ9TtN9w+9h+FBVzYK8EE5NRXUUdzE0MgDIw2kEVMx5NNPPWs5041LqWqsaRdpHzF8RfAd98P8AxZb6zpqvPamTcIwNwQd+K9itfFNvrPgqS90nbBdSRYhUx4xJj0+tdtc2sN0Ck0SSqOzDNU4/D2nqMrbInsowK+SwWUrK8VOdF+7LWx7mIzL67RjCsvejpfyPknS739ptNF8WXN3DbXt7FMp0a32qPMTPOfwrt9M1/wCNOqeK/h99s0aDS9BVHHifLA7zj5celfRI0+FFAUMMdPmNQ3Wl29+ssMys0fHG419dLEe6/dPAjCz36nDeMraLRYYJ9LsVvld8SA3G3aCeuM11+lLYWNoscZXAUMVJ3EE1Qv8A4daHfmNprZ2MRyuJCMVpWPh2xsi0sURDsMEk54r52jFrEua6o9Wc4SpqLb0PKfFHiTxxFF4hTSII5ZFmjGmEgDcmfn/IVaufEnjH/hYmgiNox4VjgH9onYMvIR/Q16k+g2WMeVjPPBobRbMIcQjnqK9eNScZWfY42qclZnj3x38YyS6Ymj6VA0z3XDtGn3fTmtf4E/D2bw3ogv8AUlK6hc8mJzkxjtg16SuiWMUoItYyW6llBq7Ei+Y3GAnAFfOUcjjLMXjq8uZ9F2PYqZo44JYKirJu7fVkob5fSkGe5zSjgYqK5kZEyDg19c32Pn72RIp29RiqGo6zBYLs3h5z91Bzk1y3iHxFf2lysUU21GODxWxpumW4skuSm6Z+SzHNNaakc1yKG3nnuDc3SeXM/WMnIA7Vo/SmuNoxTR0qtwP/2Q==" alt="Guru Nanak Dev Engineering College logo" class="w-20 h-20 rounded-2xl bg-white p-1 shrink-0">
                <div>
                    <h2 class="text-lg font-bold text-white leading-snug">Guru Nanak Dev Engineering College, Bidar</h2>
                    <p class="text-sm text-slate-400 mt-1">Department of Computer Science and Engineering</p>
                </div>
            </div>
            <div>
                <h3 class="text-lg font-bold text-amber-500 mb-1">Team G-29</h3>
                <ul class="text-sm text-slate-300"><li class="flex justify-between gap-3 py-2 border-b border-slate-800 last:border-0"><span>Md Zeeshan Ahmed</span><span class="text-slate-400 tabular-nums">3GN24CS062</span></li><li class="flex justify-between gap-3 py-2 border-b border-slate-800 last:border-0"><span>Mirza Nadeem Baig</span><span class="text-slate-400 tabular-nums">3GN23CS044</span></li><li class="flex justify-between gap-3 py-2 border-b border-slate-800 last:border-0"><span>Abdul Nabil Saquib</span><span class="text-slate-400 tabular-nums">3GN24CS002</span></li><li class="flex justify-between gap-3 py-2 border-b border-slate-800 last:border-0"><span>Abdul Mohimeen Qureshi</span><span class="text-slate-400 tabular-nums">3GN24CS001</span></li></ul>
            </div>
            <div class="md:text-right">
                <p class="text-sm text-slate-400">Project guide</p>
                <p class="text-lg font-bold text-white">Prof. Sandeep</p>
            </div>
        </section>

        
        <!-- Search & Dynamic Filter Section -->
        <section class="mb-8 space-y-5">
            <!-- Hero Header -->
            <div class="flex flex-col md:flex-row md:items-center justify-between gap-4">
                <div>
                    <h1 id="view-title" class="text-3xl font-extrabold tracking-tight text-white flex items-center gap-3">
                        <span>Explore Movies</span>
                    </h1>
                    <p id="view-subtitle" class="text-slate-400 text-sm mt-1">Pulse of Cinema & Reviews — discover, review, and rate top films.</p>
                </div>
                
                <!-- Search Input Bar -->
                <div class="relative w-full md:w-80">
                    <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400"></i>
                    <input type="text" id="search-input" oninput="handleFilterChange()" placeholder="Search title, cast, director..." class="w-full bg-slate-900/80 border border-slate-800 rounded-xl pl-10 pr-10 py-2.5 text-sm text-white placeholder-slate-500 focus:outline-none focus:ring-2 focus:ring-amber-500 focus:border-transparent transition shadow-inner">
                    <button id="clear-search" onclick="clearSearch()" class="hidden absolute right-3 top-1/2 -translate-y-1/2 text-slate-400 hover:text-white">
                        <i class="fa-solid fa-xmark"></i>
                    </button>
                </div>
            </div>

            <!-- Filters Bar -->
            <div class="glass-panel p-4 rounded-2xl flex flex-col lg:flex-row items-stretch lg:items-center justify-between gap-4">
                <!-- Genre Pills -->
                <div class="flex items-center gap-2 overflow-x-auto pb-1 lg:pb-0 custom-scrollbar" id="genre-pills">
                    <!-- Dynamic genre pills rendered here -->
                </div>

                <!-- Secondary Filters: Min Rating & Sorting -->
                <div class="flex flex-wrap items-center gap-4 text-xs sm:text-sm text-slate-300">
                    <!-- Minimum Rating Filter -->
                    <div class="flex items-center gap-2 bg-slate-900/60 px-3 py-1.5 rounded-xl border border-slate-800">
                        <label for="min-rating-select" class="text-amber-400 font-semibold whitespace-nowrap"><i class="fa-solid fa-star mr-1"></i>Min Rating:</label>
                        <select id="min-rating-select" onchange="handleFilterChange()" class="bg-slate-800 border border-slate-700 rounded-lg px-2 py-1 text-white focus:outline-none focus:ring-1 focus:ring-amber-500 text-xs">
                            <option value="0">All Ratings</option>
                            <option value="4.5">4.5+ Stars</option>
                            <option value="4.0">4.0+ Stars</option>
                            <option value="3.0">3.0+ Stars</option>
                        </select>
                    </div>

                    <!-- Sort Selector -->
                    <div class="flex items-center gap-2 bg-slate-900/60 px-3 py-1.5 rounded-xl border border-slate-800">
                        <label for="sort-select" class="text-slate-400 font-medium whitespace-nowrap"><i class="fa-solid fa-arrow-down-wide-short mr-1"></i>Sort:</label>
                        <select id="sort-select" onchange="handleFilterChange()" class="bg-slate-800 border border-slate-700 rounded-lg px-2 py-1 text-white focus:outline-none focus:ring-1 focus:ring-amber-500 text-xs">
                            <option value="rating-desc">Highest Rated</option>
                            <option value="popularity-desc">Most Popular</option>
                            <option value="year-desc">Newest First</option>
                            <option value="year-asc">Oldest First</option>
                            <option value="title-asc">Title (A-Z)</option>
                        </select>
                    </div>
                </div>
            </div>
        </section>

        <!-- Movie Cards Grid -->
        <section>
            <div id="movies-grid" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6">
                <!-- Dynamic Movie Cards Rendered Here -->
            </div>

            <!-- Empty State Display -->
            <div id="empty-state" class="hidden flex-col items-center justify-center py-20 text-center">
                <div class="w-20 h-20 rounded-3xl bg-slate-900 border border-slate-800 flex items-center justify-center text-slate-500 text-3xl mb-4 shadow-xl">
                    <i class="fa-solid fa-film"></i>
                </div>
                <h3 class="text-xl font-bold text-slate-200">No movies found</h3>
                <p class="text-slate-400 max-w-sm mt-1 text-xs sm:text-sm">No films matched your search, genre, or minimum rating filters.</p>
                <button onclick="resetFilters()" class="mt-4 px-4 py-2 bg-slate-800 hover:bg-slate-700 text-amber-400 text-xs sm:text-sm font-semibold rounded-xl border border-slate-700 transition">
                    Reset All Filters
                </button>
            </div>
        </section>
    </main>

    <!-- Footer -->
    <footer class="border-t border-slate-800/80 bg-slate-950 py-8 mt-12 text-center text-xs text-slate-500">
        <div class="max-w-7xl mx-auto px-4 flex flex-col sm:flex-row items-center justify-between gap-4">
            <div class="flex items-center gap-2">
                <div class="w-6 h-6 rounded-lg bg-gradient-to-tr from-amber-500 to-rose-500 flex items-center justify-center text-slate-950 font-bold text-xs">CP</div>
                <span class="text-slate-300 font-bold">CinePulse Platform</span>
            </div>
            <p>&copy; 2026 CinePulse. Built with HTML5, Tailwind CSS, and LocalStorage persistence.</p>
        </div>
    </footer>

    <!-- ==================== MODALS ==================== -->

    <!-- Movie Detail Modal with Trailer Support -->
    <div id="movie-detail-modal" class="fixed inset-0 z-50 hidden bg-slate-950/85 backdrop-blur-md flex items-center justify-center p-3 sm:p-4 md:p-6 overflow-y-auto">
        <div class="glass-panel rounded-3xl w-full max-w-4xl max-h-[90vh] flex flex-col shadow-2xl overflow-hidden relative animate-in fade-in zoom-in duration-200 border border-slate-700/50">
            <!-- Close Button -->
            <button onclick="closeDetailModal()" class="absolute top-4 right-4 z-20 w-10 h-10 rounded-full bg-slate-950/80 text-slate-300 hover:text-white hover:bg-slate-900 border border-slate-700 flex items-center justify-center transition shadow-lg">
                <i class="fa-solid fa-xmark text-lg"></i>
            </button>

            <!-- Scrollable Content -->
            <div class="overflow-y-auto custom-scrollbar flex-grow">
                <!-- Movie Header / Backdrop Banner -->
                <div class="relative h-64 sm:h-80 w-full overflow-hidden bg-slate-950">
                    <img id="modal-backdrop" src="" alt="Backdrop" class="w-full h-full object-cover opacity-35 blur-sm scale-105">
                    <div class="absolute inset-0 bg-gradient-to-t from-slate-950 via-slate-950/60 to-transparent"></div>
                    
                    <!-- Content Over Banner -->
                    <div class="absolute bottom-4 left-4 right-4 sm:left-6 sm:right-6 flex flex-col sm:flex-row gap-4 sm:items-end">
                        <img id="modal-poster" src="" alt="Poster" class="w-28 sm:w-36 h-40 sm:h-52 object-cover rounded-2xl border-2 border-slate-700 shadow-2xl shrink-0">
                        <div class="flex-grow space-y-2">
                            <div id="modal-genre-tags" class="flex flex-wrap gap-1.5"></div>
                            <h2 id="modal-title" class="text-2xl sm:text-4xl font-extrabold text-white tracking-tight"></h2>
                            <div class="flex flex-wrap items-center gap-x-4 gap-y-1 text-xs sm:text-sm text-slate-300">
                                <span><i class="fa-solid fa-calendar mr-1 text-amber-500"></i><span id="modal-year"></span></span>
                                <span><i class="fa-solid fa-user-gear mr-1 text-amber-500"></i><span id="modal-director"></span></span>
                                <span class="flex items-center text-amber-400 font-bold">
                                    <i class="fa-solid fa-star text-amber-400 mr-1"></i>
                                    <span id="modal-rating"></span>/5 (<span id="modal-reviews-count"></span> reviews)
                                </span>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Modal Body Grid -->
                <div class="p-4 sm:p-6 space-y-6">
                    <!-- Actions Bar -->
                    <div class="flex flex-wrap items-center justify-between gap-3 border-b border-slate-800/80 pb-4">
                        <div class="flex items-center gap-3">
                            <button id="modal-btn-watchlist" onclick="toggleWatchlistFromModal()" class="px-4 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 text-xs sm:text-sm font-semibold transition flex items-center gap-2 border border-slate-700">
                                <i class="fa-regular fa-bookmark"></i> <span>Watchlist</span>
                            </button>
                            <button id="modal-btn-favorite" onclick="toggleFavoriteFromModal()" class="px-4 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 text-xs sm:text-sm font-semibold transition flex items-center gap-2 border border-slate-700">
                                <i class="fa-regular fa-heart"></i> <span>Favorite</span>
                            </button>
                        </div>
                    </div>

                    <!-- Synopsis & Trailer Media Box -->
                    <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                        <div class="lg:col-span-2 space-y-4">
                            <div>
                                <h3 class="text-xs font-bold text-amber-400 uppercase tracking-wider mb-1">Synopsis</h3>
                                <p id="modal-synopsis" class="text-slate-300 text-sm sm:text-base leading-relaxed"></p>
                            </div>
                            <div>
                                <h3 class="text-xs font-bold text-amber-400 uppercase tracking-wider mb-1">Cast</h3>
                                <p id="modal-cast" class="text-slate-300 text-sm"></p>
                            </div>
                        </div>
                        
                        <!-- Trailer Embed Container -->
                        <div class="space-y-2">
                            <h3 class="text-xs font-bold text-amber-400 uppercase tracking-wider">Official Trailer</h3>
                            <div id="trailer-container" class="w-full aspect-video bg-slate-950 rounded-2xl overflow-hidden border border-slate-800 flex items-center justify-center">
                                <!-- Dynamic Trailer iFrame or Fallback -->
                            </div>
                        </div>
                    </div>

                    <!-- Interactive Ratings & Reviews Section -->
                    <div class="border-t border-slate-800/80 pt-6 space-y-6">
                        <h3 class="text-lg font-bold text-white flex items-center justify-between">
                            <span>User Ratings & Reviews</span>
                        </h3>

                        <!-- Add Review Form -->
                        <div class="glass-card rounded-2xl p-4 sm:p-5 space-y-4 border border-slate-700/50">
                            <h4 class="text-sm font-semibold text-slate-200">Write a Review</h4>
                            
                            <!-- Star Selection -->
                            <div class="flex items-center gap-3">
                                <span class="text-xs text-slate-400">Your Rating:</span>
                                <div id="star-input" class="star-rating flex text-amber-400 text-xl gap-1">
                                    <i class="fa-regular fa-star" data-rating="1" onclick="setFormRating(1)"></i>
                                    <i class="fa-regular fa-star" data-rating="2" onclick="setFormRating(2)"></i>
                                    <i class="fa-regular fa-star" data-rating="3" onclick="setFormRating(3)"></i>
                                    <i class="fa-regular fa-star" data-rating="4" onclick="setFormRating(4)"></i>
                                    <i class="fa-regular fa-star" data-rating="5" onclick="setFormRating(5)"></i>
                                </div>
                                <span id="rating-label" class="text-xs font-bold text-amber-400">Select rating</span>
                            </div>

                            <form id="review-form" onsubmit="submitReview(event)" class="space-y-3">
                                <div>
                                    <input type="text" id="review-user" required placeholder="Your Name or Username" class="w-full bg-slate-900 border border-slate-800 rounded-xl px-3.5 py-2 text-xs sm:text-sm text-white placeholder-slate-500 focus:outline-none focus:ring-2 focus:ring-amber-500">
                                </div>
                                <div>
                                    <textarea id="review-text" rows="3" required placeholder="Write your honest review or thoughts..." class="w-full bg-slate-900 border border-slate-800 rounded-xl px-3.5 py-2 text-xs sm:text-sm text-white placeholder-slate-500 focus:outline-none focus:ring-2 focus:ring-amber-500 custom-scrollbar"></textarea>
                                </div>
                                <button type="submit" class="px-5 py-2 bg-gradient-to-r from-amber-500 to-amber-600 hover:from-amber-400 hover:to-amber-500 text-slate-950 font-extrabold rounded-xl text-xs sm:text-sm transition shadow-lg shadow-amber-500/10">
                                    Post Review
                                </button>
                            </form>
                        </div>

                        <!-- Existing Reviews List -->
                        <div id="modal-reviews-list" class="space-y-3">
                            <!-- Dynamic Reviews Rendered Here -->
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Add Custom Movie Modal -->
    <div id="add-movie-modal" class="fixed inset-0 z-50 hidden bg-slate-950/85 backdrop-blur-md flex items-center justify-center p-3 sm:p-4 overflow-y-auto">
        <div class="glass-panel border border-slate-700/60 rounded-3xl w-full max-w-2xl max-h-[90vh] flex flex-col shadow-2xl overflow-hidden relative">
            <!-- Modal Header -->
            <div class="p-5 border-b border-slate-800/80 flex items-center justify-between">
                <h3 class="text-xl font-bold text-white flex items-center gap-2">
                    <i class="fa-solid fa-clapperboard text-amber-400"></i> Add Custom Movie
                </h3>
                <button onclick="closeAddMovieModal()" class="text-slate-400 hover:text-white">
                    <i class="fa-solid fa-xmark text-lg"></i>
                </button>
            </div>

            <!-- Form Content -->
            <form onsubmit="handleSaveCustomMovie(event)" class="p-5 overflow-y-auto custom-scrollbar space-y-4 text-xs sm:text-sm">
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div class="space-y-1">
                        <label class="font-medium text-slate-300">Movie Title *</label>
                        <input type="text" id="add-title" required placeholder="e.g. Inception" class="w-full bg-slate-900 border border-slate-800 rounded-xl px-3 py-2 text-white focus:outline-none focus:ring-2 focus:ring-amber-500">
                    </div>
                    <div class="space-y-1">
                        <label class="font-medium text-slate-300">Release Year *</label>
                        <input type="number" id="add-year" min="1900" max="2030" required placeholder="2024" class="w-full bg-slate-900 border border-slate-800 rounded-xl px-3 py-2 text-white focus:outline-none focus:ring-2 focus:ring-amber-500">
                    </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div class="space-y-1">
                        <label class="font-medium text-slate-300">Genre(s) * (comma separated)</label>
                        <input type="text" id="add-genre" required placeholder="Action, Sci-Fi, Thriller" class="w-full bg-slate-900 border border-slate-800 rounded-xl px-3 py-2 text-white focus:outline-none focus:ring-2 focus:ring-amber-500">
                    </div>
                    <div class="space-y-1">
                        <label class="font-medium text-slate-300">Director *</label>
                        <input type="text" id="add-director" required placeholder="e.g. Christopher Nolan" class="w-full bg-slate-900 border border-slate-800 rounded-xl px-3 py-2 text-white focus:outline-none focus:ring-2 focus:ring-amber-500">
                    </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div class="space-y-1">
                        <label class="font-medium text-slate-300">Poster Image URL *</label>
                        <input type="url" id="add-poster" required placeholder="https://images.unsplash.com/photo-..." class="w-full bg-slate-900 border border-slate-800 rounded-xl px-3 py-2 text-white focus:outline-none focus:ring-2 focus:ring-amber-500">
                    </div>
                    <div class="space-y-1">
                        <label class="font-medium text-slate-300">YouTube Trailer Embed URL</label>
                        <input type="url" id="add-trailer" placeholder="Paste a YouTube link (watch, youtu.be, or embed URL)" class="w-full bg-slate-900 border border-slate-800 rounded-xl px-3 py-2 text-white focus:outline-none focus:ring-2 focus:ring-amber-500">
                    </div>
                </div>

                <div class="space-y-1">
                    <label class="font-medium text-slate-300">Cast Members (comma separated)</label>
                    <input type="text" id="add-cast" placeholder="Leonardo DiCaprio, Joseph Gordon-Levitt" class="w-full bg-slate-900 border border-slate-800 rounded-xl px-3 py-2 text-white focus:outline-none focus:ring-2 focus:ring-amber-500">
                </div>

                <div class="space-y-1">
                    <label class="font-medium text-slate-300">Synopsis / Overview *</label>
                    <textarea id="add-synopsis" rows="3" required placeholder="Brief description of the movie plot..." class="w-full bg-slate-900 border border-slate-800 rounded-xl px-3 py-2 text-white focus:outline-none focus:ring-2 focus:ring-amber-500 custom-scrollbar"></textarea>
                </div>

                <div class="pt-2 flex justify-end gap-3">
                    <button type="button" onclick="closeAddMovieModal()" class="px-4 py-2 bg-slate-800 hover:bg-slate-700 text-slate-300 font-semibold rounded-xl">Cancel</button>
                    <button type="submit" class="px-5 py-2 bg-gradient-to-r from-amber-500 to-amber-600 text-slate-950 font-bold rounded-xl shadow-lg shadow-amber-500/20">Save Movie</button>
                </div>
            </form>
        </div>
    </div>

    <!-- Toast Notification -->
    <div id="toast" class="fixed bottom-5 right-5 z-50 transform translate-y-20 opacity-0 transition-all duration-300 pointer-events-none bg-slate-900 border border-slate-700 text-white px-4 py-3 rounded-2xl shadow-2xl flex items-center gap-3">
        <i id="toast-icon" class="fa-solid fa-circle-check text-amber-400 text-lg"></i>
        <span id="toast-message" class="text-xs sm:text-sm font-medium">Notification message</span>
    </div>

    <!-- ==================== JAVASCRIPT ==================== -->
    <script>
        // Catalog Data
        const initialMovies = [
            {
                id: "m1",
                title: "Dune: Part Two",
                year: 2024,
                genres: ["Sci-Fi", "Adventure"],
                director: "Denis Villeneuve",
                cast: ["Timothée Chalamet", "Zendaya", "Rebecca Ferguson"],
                poster: "https://images.unsplash.com/photo-1534447677768-be436bb09401?q=80&w=800&auto=format&fit=crop",
                trailer: "https://www.youtube.com/embed/Way9Dexny3w",
                synopsis: "Paul Atreides unites with Chani and the Fremen while seeking revenge against the conspirators who destroyed his family.",
                popularity: 98,
                reviews: [
                    { id: "r1", user: "Alex Mercer", rating: 5, text: "A masterclass in sci-fi cinema!", date: "2024-03-02" },
                    { id: "r2", user: "Sarah K.", rating: 5, text: "Visually unmatchable.", date: "2024-03-05" }
                ]
            },
            {
                id: "m2",
                title: "Oppenheimer",
                year: 2023,
                genres: ["Drama", "History"],
                director: "Christopher Nolan",
                cast: ["Cillian Murphy", "Emily Blunt", "Robert Downey Jr."],
                poster: "https://images.unsplash.com/photo-1440404653325-ab127d49abc1?q=80&w=800&auto=format&fit=crop",
                trailer: "https://www.youtube.com/embed/uYPbbksJxIg",
                synopsis: "The story of American scientist J. Robert Oppenheimer and his role in the development of the atomic bomb during World War II.",
                popularity: 95,
                reviews: [
                    { id: "r3", user: "David B.", rating: 5, text: "Cillian Murphy gives a defining performance.", date: "2023-07-22" }
                ]
            },
            {
                id: "m3",
                title: "Interstellar",
                year: 2014,
                genres: ["Sci-Fi", "Drama"],
                director: "Christopher Nolan",
                cast: ["Matthew McConaughey", "Anne Hathaway"],
                poster: "https://images.unsplash.com/photo-1506703719100-a0f3a48c0f86?q=80&w=800&auto=format&fit=crop",
                trailer: "https://www.youtube.com/embed/zSWdZVtXT7E",
                synopsis: "A team of explorers travel through a wormhole in space in an attempt to ensure humanity's survival.",
                popularity: 92,
                reviews: [
                    { id: "r4", user: "SpaceFan", rating: 5, text: "Hans Zimmer's score gives me goosebumps every single time.", date: "2023-11-10" }
                ]
            },
            {
                id: "m4",
                title: "The Dark Knight",
                year: 2008,
                genres: ["Action", "Crime"],
                director: "Christopher Nolan",
                cast: ["Christian Bale", "Heath Ledger"],
                poster: "https://images.unsplash.com/photo-1509198397868-475647b2a1e5?q=80&w=800&auto=format&fit=crop",
                trailer: "https://www.youtube.com/embed/EXeTwQWrcwY",
                synopsis: "When the menace known as the Joker wreaks chaos on Gotham, Batman must accept a great test of his ability to fight injustice.",
                popularity: 97,
                reviews: [
                    { id: "r5", user: "GothamReviewer", rating: 5, text: "Heath Ledger's performance is unrivaled.", date: "2023-09-15" }
                ]
            }
        ];

        // Global State Variables
        let movies = [];
        let watchlist = [];
        let favorites = [];
        let currentTab = 'all';
        let selectedGenre = 'All';
        let currentMovieDetailId = null;
        let selectedUserRating = 0;

        document.addEventListener('DOMContentLoaded', () => {
            initStorage();
            renderGenrePills();
            renderMovies();
            updateBadges();
        });

        function initStorage() {
            const savedMovies = localStorage.getItem('cinepulse_movies');
            const savedWatchlist = localStorage.getItem('cinepulse_watchlist');
            const savedFavorites = localStorage.getItem('cinepulse_favorites');

            movies = savedMovies ? JSON.parse(savedMovies) : initialMovies;
            watchlist = savedWatchlist ? JSON.parse(savedWatchlist) : ['m1'];
            favorites = savedFavorites ? JSON.parse(savedFavorites) : ['m1', 'm4'];

            if (!savedMovies) saveToStorage();
        }

        function saveToStorage() {
            localStorage.setItem('cinepulse_movies', JSON.stringify(movies));
            localStorage.setItem('cinepulse_watchlist', JSON.stringify(watchlist));
            localStorage.setItem('cinepulse_favorites', JSON.stringify(favorites));
            updateBadges();
        }

        function getAverageRating(movie) {
            if (!movie.reviews || movie.reviews.length === 0) return 0;
            const sum = movie.reviews.reduce((acc, r) => acc + Number(r.rating), 0);
            return (sum / movie.reviews.length).toFixed(1);
        }

        function updateBadges() {
            document.getElementById('watchlist-badge').textContent = watchlist.length;
            document.getElementById('favorites-badge').textContent = favorites.length;
        }

        function switchTab(tab) {
            currentTab = tab;
            const tabs = ['all', 'watchlist', 'favorites'];
            tabs.forEach(t => {
                const navBtn = document.getElementById(`nav-${t}`);
                const mobBtn = document.getElementById(`mobile-nav-${t}`);
                if (t === tab) {
                    if (navBtn) navBtn.className = "px-4 py-2 rounded-lg text-sm font-semibold transition-all duration-200 bg-amber-500 text-slate-950 shadow-md";
                    if (mobBtn) mobBtn.className = "flex flex-col items-center p-2 text-amber-400 font-medium";
                } else {
                    if (navBtn) navBtn.className = "px-4 py-2 rounded-lg text-sm font-medium text-slate-300 hover:text-white hover:bg-slate-800/60 transition-all duration-200";
                    if (mobBtn) mobBtn.className = "flex flex-col items-center p-2 text-slate-400 hover:text-white";
                }
            });

            const titleEl = document.getElementById('view-title');
            const subEl = document.getElementById('view-subtitle');

            if (tab === 'all') {
                titleEl.innerHTML = `<span>Explore Movies</span>`;
                subEl.textContent = "Pulse of Cinema & Reviews — discover, review, and rate top films.";
            } else if (tab === 'watchlist') {
                titleEl.innerHTML = `<span class="text-amber-400"><i class="fa-solid fa-bookmark mr-2"></i>My Watchlist</span>`;
                subEl.textContent = "Movies saved to watch next.";
            } else if (tab === 'favorites') {
                titleEl.innerHTML = `<span class="text-rose-400"><i class="fa-solid fa-heart mr-2"></i>My Favorites</span>`;
                subEl.textContent = "Your favorite cinematic masterpieces.";
            }

            renderMovies();
        }

        function renderGenrePills() {
            const allGenres = new Set(['All']);
            movies.forEach(m => m.genres.forEach(g => allGenres.add(g.trim())));

            const container = document.getElementById('genre-pills');
            container.innerHTML = '';

            allGenres.forEach(genre => {
                const isSelected = genre === selectedGenre;
                const pill = document.createElement('button');
                pill.onclick = () => selectGenre(genre);
                pill.className = `px-3 py-1.5 rounded-xl text-xs font-semibold whitespace-nowrap transition-all ${
                    isSelected 
                    ? 'bg-amber-500 text-slate-950 shadow-md shadow-amber-500/20' 
                    : 'bg-slate-800/80 text-slate-300 hover:bg-slate-700 hover:text-white'
                }`;
                pill.textContent = genre;
                container.appendChild(pill);
            });
        }

        function selectGenre(genre) {
            selectedGenre = genre;
            renderGenrePills();
            renderMovies();
        }

        function handleFilterChange() {
            const searchInput = document.getElementById('search-input');
            const clearBtn = document.getElementById('clear-search');
            clearBtn.classList.toggle('hidden', searchInput.value.trim() === '');
            renderMovies();
        }

        function clearSearch() {
            document.getElementById('search-input').value = '';
            document.getElementById('clear-search').classList.add('hidden');
            renderMovies();
        }

        function resetFilters() {
            selectedGenre = 'All';
            document.getElementById('search-input').value = '';
            document.getElementById('clear-search').classList.add('hidden');
            document.getElementById('min-rating-select').value = '0';
            document.getElementById('sort-select').value = 'rating-desc';
            renderGenrePills();
            renderMovies();
        }

        function getFilteredMovies() {
            const searchVal = document.getElementById('search-input').value.toLowerCase().trim();
            const minRating = parseFloat(document.getElementById('min-rating-select').value) || 0;
            const sortBy = document.getElementById('sort-select').value;

            return movies.filter(movie => {
                if (currentTab === 'watchlist' && !watchlist.includes(movie.id)) return false;
                if (currentTab === 'favorites' && !favorites.includes(movie.id)) return false;
                if (selectedGenre !== 'All' && !movie.genres.includes(selectedGenre)) return false;

                const avgRating = parseFloat(getAverageRating(movie)) || 0;
                if (avgRating < minRating) return false;

                if (searchVal) {
                    const matchTitle = movie.title.toLowerCase().includes(searchVal);
                    const matchDirector = movie.director.toLowerCase().includes(searchVal);
                    const matchCast = movie.cast && movie.cast.some(c => c.toLowerCase().includes(searchVal));
                    if (!matchTitle && !matchDirector && !matchCast) return false;
                }

                return true;
            }).sort((a, b) => {
                const avgA = parseFloat(getAverageRating(a)) || 0;
                const avgB = parseFloat(getAverageRating(b)) || 0;

                if (sortBy === 'rating-desc') return avgB - avgA;
                if (sortBy === 'popularity-desc') return b.popularity - a.popularity;
                if (sortBy === 'year-desc') return b.year - a.year;
                if (sortBy === 'year-asc') return a.year - b.year;
                if (sortBy === 'title-asc') return a.title.localeCompare(b.title);
                return 0;
            });
        }

        function renderMovies() {
            const grid = document.getElementById('movies-grid');
            const emptyState = document.getElementById('empty-state');
            const filtered = getFilteredMovies();

            grid.innerHTML = '';

            if (filtered.length === 0) {
                emptyState.classList.remove('hidden');
                emptyState.classList.add('flex');
                return;
            } else {
                emptyState.classList.add('hidden');
                emptyState.classList.remove('flex');
            }

            filtered.forEach(movie => {
                const isWatchlisted = watchlist.includes(movie.id);
                const isFavorited = favorites.includes(movie.id);
                const avgRating = getAverageRating(movie);

                const card = document.createElement('div');
                card.className = "group glass-card rounded-2xl overflow-hidden shadow-xl hover:shadow-2xl hover:border-slate-700/80 transition-all duration-300 flex flex-col relative";
                
                card.innerHTML = `
                    <div class="relative aspect-[2/3] overflow-hidden bg-slate-950 cursor-pointer" onclick="openMovieDetail('${movie.id}')">
                        <img src="${movie.poster}" alt="${movie.title}" onerror="this.src='https://images.unsplash.com/photo-1489599849927-2ee91cede3ba?q=80&w=800&auto=format&fit=crop'" class="w-full h-full object-cover group-hover:scale-105 transition duration-500 opacity-90 group-hover:opacity-100">
                        <div class="absolute inset-0 bg-gradient-to-t from-slate-950 via-transparent to-black/30"></div>
                        
                        <div class="absolute top-3 left-3 bg-slate-950/80 backdrop-blur-md border border-slate-700/60 px-2.5 py-1 rounded-lg text-xs font-bold text-amber-400 flex items-center gap-1.5 shadow">
                            <i class="fa-solid fa-star"></i>
                            <span>${avgRating > 0 ? avgRating : 'N/A'}</span>
                        </div>

                        <div class="absolute top-3 right-3 flex flex-col gap-2">
                            <button onclick="event.stopPropagation(); toggleWatchlist('${movie.id}')" title="Watchlist" class="w-8 h-8 rounded-full ${isWatchlisted ? 'bg-amber-500 text-slate-950' : 'bg-slate-900/80 text-slate-300 hover:text-white'} backdrop-blur-md border border-slate-700/60 flex items-center justify-center transition hover:scale-110 shadow">
                                <i class="fa-solid fa-bookmark text-xs"></i>
                            </button>
                            <button onclick="event.stopPropagation(); toggleFavorite('${movie.id}')" title="Favorite" class="w-8 h-8 rounded-full ${isFavorited ? 'bg-rose-500 text-white' : 'bg-slate-900/80 text-slate-300 hover:text-rose-400'} backdrop-blur-md border border-slate-700/60 flex items-center justify-center transition hover:scale-110 shadow">
                                <i class="fa-solid fa-heart text-xs"></i>
                            </button>
                        </div>
                    </div>

                    <div class="p-4 flex flex-col flex-grow justify-between space-y-3">
                        <div>
                            <div class="flex items-center justify-between text-xs text-slate-400 mb-1">
                                <span>${movie.year}</span>
                                <span>${movie.director}</span>
                            </div>
                            <h3 onclick="openMovieDetail('${movie.id}')" class="text-base font-bold text-white group-hover:text-amber-400 transition cursor-pointer line-clamp-1">
                                ${movie.title}
                            </h3>
                            <div class="flex flex-wrap gap-1 mt-2">
                                ${movie.genres.slice(0, 2).map(g => `<span class="px-2 py-0.5 rounded-md bg-slate-800/80 text-[12px] font-medium text-slate-300">${g}</span>`).join('')}
                            </div>
                        </div>

                        <div class="pt-2 border-t border-slate-800/80 flex items-center justify-between text-xs text-slate-400">
                            <span><i class="fa-solid fa-comments text-slate-500 mr-1"></i>${movie.reviews ? movie.reviews.length : 0}</span>
                            <button onclick="openMovieDetail('${movie.id}')" class="text-amber-400 hover:text-amber-300 font-semibold flex items-center gap-1">
                                View Pulse <i class="fa-solid fa-chevron-right text-[12px]"></i>
                            </button>
                        </div>
                    </div>
                `;

                grid.appendChild(card);
            });
        }

        function toggleWatchlist(movieId) {
            const index = watchlist.indexOf(movieId);
            if (index > -1) {
                watchlist.splice(index, 1);
                showToast('Removed from Watchlist');
            } else {
                watchlist.push(movieId);
                showToast('Added to Watchlist');
            }
            saveToStorage();
            renderMovies();
            if (currentMovieDetailId === movieId) updateModalActionButtons(movieId);
        }

        function toggleFavorite(movieId) {
            const index = favorites.indexOf(movieId);
            if (index > -1) {
                favorites.splice(index, 1);
                showToast('Removed from Favorites');
            } else {
                favorites.push(movieId);
                showToast('Added to Favorites');
            }
            saveToStorage();
            renderMovies();
            if (currentMovieDetailId === movieId) updateModalActionButtons(movieId);
        }

        function getYouTubeEmbedUrl(value) {
            if (!value) return null;
            try {
                const url = new URL(value.trim());
                const host = url.hostname.replace(/^www\./, '').replace(/^m\./, '');
                let videoId = '';
                if (host === 'youtu.be') {
                    videoId = url.pathname.split('/').filter(Boolean)[0] || '';
                } else if (host === 'youtube.com' || host === 'youtube-nocookie.com') {
                    if (url.pathname === '/watch') videoId = url.searchParams.get('v') || '';
                    else if (/^\/(embed|shorts|live)\//.test(url.pathname))
                        videoId = url.pathname.split('/').filter(Boolean)[1] || '';
                }
                if (!/^[a-zA-Z0-9_-]{11}$/.test(videoId)) return null;
                return `https://www.youtube-nocookie.com/embed/${videoId}?rel=0&playsinline=1`;
            } catch (error) { return null; }
        }

        function escapeHtml(value) {
            return String(value ?? '').replace(/[&<>"']/g, char => ({
                '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
            })[char]);
        }

        function openMovieDetail(movieId) {
            const movie = movies.find(m => m.id === movieId);
            if (!movie) return;

            currentMovieDetailId = movieId;

            document.getElementById('modal-poster').src = movie.poster;
            document.getElementById('modal-backdrop').src = movie.poster;
            document.getElementById('modal-title').textContent = movie.title;
            document.getElementById('modal-year').textContent = movie.year;
            document.getElementById('modal-director').textContent = movie.director;
            document.getElementById('modal-synopsis').textContent = movie.synopsis;
            document.getElementById('modal-cast').textContent = movie.cast ? movie.cast.join(', ') : 'N/A';
            
            const genreContainer = document.getElementById('modal-genre-tags');
            genreContainer.innerHTML = movie.genres.map(g => `<span class="px-2.5 py-0.5 rounded-full bg-amber-500/20 border border-amber-500/40 text-amber-300 text-xs font-semibold">${g}</span>`).join('');

            // YouTube trailer player: accepts embed, watch, youtu.be and Shorts URLs.
            const trailerContainer = document.getElementById('trailer-container');
            const trailerEmbedUrl = getYouTubeEmbedUrl(movie.trailer);
            if (trailerEmbedUrl) {
                trailerContainer.innerHTML = `
                    <iframe class="w-full h-full" src="${trailerEmbedUrl}"
                        title="${escapeHtml(movie.title)} official trailer" frameborder="0"
                        loading="lazy" referrerpolicy="strict-origin-when-cross-origin"
                        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
                        allowfullscreen></iframe>`;
            } else {
                const searchUrl = `https://www.youtube.com/results?search_query=${encodeURIComponent(movie.title + ' official trailer')}`;
                trailerContainer.innerHTML = `
                    <a href="${searchUrl}" target="_blank" rel="noopener noreferrer"
                       class="w-full h-full min-h-40 flex flex-col items-center justify-center gap-3 text-center p-4 hover:bg-slate-900 transition">
                        <span class="w-14 h-14 rounded-full bg-red-600 flex items-center justify-center shadow-lg">
                            <i class="fa-brands fa-youtube text-2xl text-white"></i>
                        </span>
                        <span class="text-sm font-semibold text-white">Watch ${escapeHtml(movie.title)} trailer on YouTube</span>
                        <span class="text-xs text-slate-400">Open YouTube trailer results</span>
                    </a>`;
            }

            updateModalRatingDisplay(movie);
            updateModalActionButtons(movieId);
            renderModalReviews(movie);
            resetReviewForm();

            document.getElementById('movie-detail-modal').classList.remove('hidden');
            document.body.style.overflow = 'hidden';
        }

        function closeDetailModal() {
            document.getElementById('movie-detail-modal').classList.add('hidden');
            document.getElementById('trailer-container').innerHTML = ''; // Clear iframe on close
            document.body.style.overflow = 'auto';
            currentMovieDetailId = null;
        }

        function updateModalRatingDisplay(movie) {
            const avg = getAverageRating(movie);
            document.getElementById('modal-rating').textContent = avg > 0 ? avg : '0.0';
            document.getElementById('modal-reviews-count').textContent = movie.reviews ? movie.reviews.length : 0;
        }

        function updateModalActionButtons(movieId) {
            const isWatchlisted = watchlist.includes(movieId);
            const isFavorited = favorites.includes(movieId);

            const wlBtn = document.getElementById('modal-btn-watchlist');
            const favBtn = document.getElementById('modal-btn-favorite');

            if (isWatchlisted) {
                wlBtn.className = "px-4 py-2 rounded-xl bg-amber-500 text-slate-950 text-xs sm:text-sm font-semibold transition flex items-center gap-2 border border-amber-400 shadow";
                wlBtn.querySelector('i').className = "fa-solid fa-bookmark";
            } else {
                wlBtn.className = "px-4 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 text-xs sm:text-sm font-semibold transition flex items-center gap-2 border border-slate-700";
                wlBtn.querySelector('i').className = "fa-regular fa-bookmark";
            }

            if (isFavorited) {
                favBtn.className = "px-4 py-2 rounded-xl bg-rose-500 text-white text-xs sm:text-sm font-semibold transition flex items-center gap-2 border border-rose-400 shadow";
                favBtn.querySelector('i').className = "fa-solid fa-heart";
            } else {
                favBtn.className = "px-4 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 text-xs sm:text-sm font-semibold transition flex items-center gap-2 border border-slate-700";
                favBtn.querySelector('i').className = "fa-regular fa-heart";
            }
        }

        function toggleWatchlistFromModal() {
            if (currentMovieDetailId) toggleWatchlist(currentMovieDetailId);
        }

        function toggleFavoriteFromModal() {
            if (currentMovieDetailId) toggleFavorite(currentMovieDetailId);
        }

        function renderModalReviews(movie) {
            const list = document.getElementById('modal-reviews-list');
            list.innerHTML = '';

            if (!movie.reviews || movie.reviews.length === 0) {
                list.innerHTML = `<p class="text-xs text-slate-500 italic py-2">No reviews yet. Be the first to share your thoughts!</p>`;
                return;
            }

            movie.reviews.slice().reverse().forEach(rev => {
                const item = document.createElement('div');
                item.className = "glass-card rounded-xl p-3.5 space-y-1.5 border border-slate-800";
                
                let starsHtml = '';
                for (let i = 1; i <= 5; i++) {
                    starsHtml += i <= rev.rating 
                        ? '<i class="fa-solid fa-star text-amber-400 text-xs"></i>' 
                        : '<i class="fa-regular fa-star text-slate-600 text-xs"></i>';
                }

                item.innerHTML = `
                    <div class="flex items-center justify-between">
                        <div class="flex items-center gap-2">
                            <div class="w-7 h-7 rounded-full bg-amber-500/20 text-amber-400 flex items-center justify-center font-bold text-xs border border-amber-500/30">
                                ${rev.user.charAt(0).toUpperCase()}
                            </div>
                            <span class="text-xs font-semibold text-slate-200">${rev.user}</span>
                        </div>
                        <div class="flex items-center gap-1">${starsHtml}</div>
                    </div>
                    <p class="text-xs text-slate-300 leading-relaxed pl-9">${rev.text}</p>
                    <div class="text-[12px] text-slate-500 text-right">${rev.date || 'Recently'}</div>
                `;
                list.appendChild(item);
            });
        }

        function setFormRating(rating) {
            selectedUserRating = rating;
            const stars = document.querySelectorAll('#star-input i');
            const label = document.getElementById('rating-label');
            const labels = ["", "Terrible (1/5)", "Poor (2/5)", "Average (3/5)", "Very Good (4/5)", "Masterpiece (5/5)"];
            label.textContent = labels[rating];

            stars.forEach((star, index) => {
                star.className = index < rating ? "fa-solid fa-star text-amber-400" : "fa-regular fa-star text-slate-600";
            });
        }

        function resetReviewForm() {
            selectedUserRating = 0;
            document.getElementById('review-user').value = '';
            document.getElementById('review-text').value = '';
            document.getElementById('rating-label').textContent = 'Select rating';
            const stars = document.querySelectorAll('#star-input i');
            stars.forEach(s => s.className = "fa-regular fa-star text-slate-600");
        }

        function submitReview(event) {
            event.preventDefault();
            if (selectedUserRating === 0) {
                showToast('Please select a rating star first!', true);
                return;
            }

            const userName = document.getElementById('review-user').value.trim();
            const reviewText = document.getElementById('review-text').value.trim();
            const movie = movies.find(m => m.id === currentMovieDetailId);
            if (!movie) return;

            if (!movie.reviews) movie.reviews = [];

            movie.reviews.push({
                id: 'r_' + Date.now(),
                user: userName,
                rating: selectedUserRating,
                text: reviewText,
                date: new Date().toISOString().split('T')[0]
            });

            saveToStorage();
            updateModalRatingDisplay(movie);
            renderModalReviews(movie);
            resetReviewForm();
            renderMovies();
            showToast('Review posted successfully!');
        }

        function openAddMovieModal() {
            document.getElementById('add-movie-modal').classList.remove('hidden');
            document.body.style.overflow = 'hidden';
        }

        function closeAddMovieModal() {
            document.getElementById('add-movie-modal').classList.add('hidden');
            document.body.style.overflow = 'auto';
        }

        function handleSaveCustomMovie(event) {
            event.preventDefault();

            const title = document.getElementById('add-title').value.trim();
            const year = parseInt(document.getElementById('add-year').value);
            const genreStr = document.getElementById('add-genre').value.trim();
            const director = document.getElementById('add-director').value.trim();
            const poster = document.getElementById('add-poster').value.trim();
            const trailer = document.getElementById('add-trailer').value.trim();
            const castStr = document.getElementById('add-cast').value.trim();
            const synopsis = document.getElementById('add-synopsis').value.trim();

            const genres = genreStr.split(',').map(g => g.trim()).filter(g => g.length > 0);
            const cast = castStr ? castStr.split(',').map(c => c.trim()).filter(c => c.length > 0) : [];

            const newMovie = {
                id: 'custom_' + Date.now(),
                title,
                year,
                genres: genres.length > 0 ? genres : ['Drama'],
                director,
                cast,
                poster,
                trailer: trailer || null,
                synopsis,
                popularity: 80,
                reviews: []
            };

            movies.unshift(newMovie);
            saveToStorage();
            renderGenrePills();
            renderMovies();

            closeAddMovieModal();
            showToast('New movie added to CinePulse!');
            event.target.reset();
        }

        let toastTimeout;
        function showToast(message, isError = false) {
            const toast = document.getElementById('toast');
            const msgEl = document.getElementById('toast-message');
            const iconEl = document.getElementById('toast-icon');

            msgEl.textContent = message;
            iconEl.className = isError 
                ? "fa-solid fa-circle-exclamation text-rose-500 text-lg" 
                : "fa-solid fa-circle-check text-amber-400 text-lg";

            toast.classList.remove('translate-y-20', 'opacity-0');
            toast.classList.add('translate-y-0', 'opacity-100');

            clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => {
                toast.classList.remove('translate-y-0', 'opacity-100');
                toast.classList.add('translate-y-20', 'opacity-0');
            }, 3000);
        }
    </script>
</body>
</html> 
[index.html](https://github.com/user-attachments/files/37028259/index.html)
