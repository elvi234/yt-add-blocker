# yt-add-blocker
blocker ads

(function() {
    console.log('Start ad blocker script');
    function blockAds() {
        const videos = document.querySelectorAll('video.video-stream.html5-main-video');
        videos.forEach(video => {
            if (document.querySelector('.ad-showing')) {
                console.log('Ad detected, skipping...');
                video.currentTime = video.duration;
            }
        });
        const adOverlays = document.querySelectorAll('.ytp-ad-player-overlay, .ytp-ad-module');
        adOverlays.forEach(ad => ad.remove());
    }
    const observer = new MutationObserver(blockAds);
    observer.observe(document.body, { childList: true, subtree: true });
    blockAds();
})();
