# TP4: La cabine isolée
[Uploading bob.kdenlive…<?xml version='1.0' encoding='utf-8'?>
<mlt LC_NUMERIC="en_US.UTF-8" producer="main_bin" root="C:/Users/2397681/Downloads" version="7.43.0">
 <profile colorspace="709" description="HD 1080p 23.98 fps" display_aspect_den="9" display_aspect_num="16" frame_rate_den="1001" frame_rate_num="24000" height="1080" progressive="1" sample_aspect_den="1" sample_aspect_num="1" width="1920"/>
 <producer id="producer0" in="00:00:00.000" out="00:05:00.042">
  <property name="length">2147483647</property>
  <property name="eof">continue</property>
  <property name="resource">black</property>
  <property name="aspect_ratio">1</property>
  <property name="mlt_service">color</property>
  <property name="kdenlive:playlistid">black_track</property>
  <property name="mlt_image_format">rgba</property>
  <property name="set.test_audio">0</property>
 </producer>
 <playlist id="playlist0">
  <property name="kdenlive:audio_track">1</property>
 </playlist>
 <playlist id="playlist1">
  <property name="kdenlive:audio_track">1</property>
 </playlist>
 <tractor id="tractor0" in="00:00:00.000">
  <property name="kdenlive:audio_track">1</property>
  <property name="kdenlive:trackheight">84</property>
  <property name="kdenlive:timeline_active">1</property>
  <property name="kdenlive:collapsed">0</property>
  <property name="kdenlive:thumbs_format"/>
  <property name="kdenlive:audio_rec"/>
  <track hide="video" producer="playlist0"/>
  <track hide="video" producer="playlist1"/>
  <filter id="filter0">
   <property name="window">75</property>
   <property name="max_gain">20dB</property>
   <property name="channel_mask">-1</property>
   <property name="mlt_service">volume</property>
   <property name="internal_added">237</property>
   <property name="disable">1</property>
  </filter>
  <filter id="filter1">
   <property name="channel">-1</property>
   <property name="mlt_service">panner</property>
   <property name="internal_added">237</property>
   <property name="start">0.5</property>
   <property name="disable">1</property>
  </filter>
  <filter id="filter2">
   <property name="iec_scale">0</property>
   <property name="prefix">meta.media.audio_level.</property>
   <property name="mlt_service">audiolevel</property>
   <property name="internal_added">237</property>
   <property name="dbpeak">1</property>
   <property name="disable">1</property>
  </filter>
 </tractor>
 <playlist id="playlist2">
  <property name="kdenlive:audio_track">1</property>
 </playlist>
 <playlist id="playlist3">
  <property name="kdenlive:audio_track">1</property>
 </playlist>
 <tractor id="tractor1" in="00:00:00.000">
  <property name="kdenlive:audio_track">1</property>
  <property name="kdenlive:trackheight">84</property>
  <property name="kdenlive:timeline_active">1</property>
  <property name="kdenlive:collapsed">0</property>
  <property name="kdenlive:thumbs_format"/>
  <property name="kdenlive:audio_rec"/>
  <track hide="video" producer="playlist2"/>
  <track hide="video" producer="playlist3"/>
  <filter id="filter3">
   <property name="window">75</property>
   <property name="max_gain">20dB</property>
   <property name="channel_mask">-1</property>
   <property name="mlt_service">volume</property>
   <property name="internal_added">237</property>
   <property name="disable">1</property>
  </filter>
  <filter id="filter4">
   <property name="channel">-1</property>
   <property name="mlt_service">panner</property>
   <property name="internal_added">237</property>
   <property name="start">0.5</property>
   <property name="disable">1</property>
  </filter>
  <filter id="filter5">
   <property name="iec_scale">0</property>
   <property name="prefix">meta.media.audio_level.</property>
   <property name="mlt_service">audiolevel</property>
   <property name="internal_added">237</property>
   <property name="dbpeak">1</property>
   <property name="disable">1</property>
  </filter>
 </tractor>
 <playlist id="playlist4"/>
 <playlist id="playlist5"/>
 <tractor id="tractor2" in="00:00:00.000">
  <property name="kdenlive:trackheight">84</property>
  <property name="kdenlive:timeline_active">1</property>
  <property name="kdenlive:collapsed">0</property>
  <property name="kdenlive:thumbs_format"/>
  <property name="kdenlive:audio_rec"/>
  <track hide="audio" producer="playlist4"/>
  <track hide="audio" producer="playlist5"/>
 </tractor>
 <playlist id="playlist6"/>
 <playlist id="playlist7"/>
 <tractor id="tractor3" in="00:00:00.000">
  <property name="kdenlive:trackheight">84</property>
  <property name="kdenlive:timeline_active">1</property>
  <property name="kdenlive:collapsed">0</property>
  <property name="kdenlive:thumbs_format"/>
  <property name="kdenlive:audio_rec"/>
  <track hide="audio" producer="playlist6"/>
  <track hide="audio" producer="playlist7"/>
 </tractor>
 <tractor id="{319c208d-34b8-4f8c-9155-21474d06f4e9}" in="00:00:00.000">
  <property name="kdenlive:uuid">{319c208d-34b8-4f8c-9155-21474d06f4e9}</property>
  <property name="kdenlive:clipname">Séquence 1</property>
  <property name="kdenlive:sequenceproperties.hasAudio">1</property>
  <property name="kdenlive:sequenceproperties.hasVideo">1</property>
  <property name="kdenlive:sequenceproperties.activeTrack">2</property>
  <property name="kdenlive:sequenceproperties.tracksCount">4</property>
  <property name="kdenlive:sequenceproperties.documentuuid">{319c208d-34b8-4f8c-9155-21474d06f4e9}</property>
  <property name="kdenlive:control_uuid">{319c208d-34b8-4f8c-9155-21474d06f4e9}</property>
  <property name="kdenlive:duration">00:00:00.000</property>
  <property name="kdenlive:maxduration">0</property>
  <property name="kdenlive:producer_type">17</property>
  <property name="kdenlive:id">3</property>
  <property name="kdenlive:clip_type">0</property>
  <property name="kdenlive:file_size">0</property>
  <property name="kdenlive:folderid">2</property>
  <property name="kdenlive:sequenceproperties.audioTarget">1</property>
  <property name="kdenlive:sequenceproperties.disablepreview">0</property>
  <property name="kdenlive:sequenceproperties.position">1</property>
  <property name="kdenlive:sequenceproperties.scrollPos">0</property>
  <property name="kdenlive:sequenceproperties.tracks">4</property>
  <property name="kdenlive:sequenceproperties.verticalzoom">1</property>
  <property name="kdenlive:sequenceproperties.videoTarget">2</property>
  <property name="kdenlive:sequenceproperties.zonein">0</property>
  <property name="kdenlive:sequenceproperties.zoneout">75</property>
  <property name="kdenlive:sequenceproperties.zoom">8</property>
  <property name="kdenlive:sequenceproperties.groups">[
]
</property>
  <property name="kdenlive:sequenceproperties.guides">[
]
</property>
  <track producer="producer0"/>
  <track producer="tractor0"/>
  <track producer="tractor1"/>
  <track producer="tractor2"/>
  <track producer="tractor3"/>
  <transition id="transition0">
   <property name="a_track">0</property>
   <property name="b_track">1</property>
   <property name="duck_threshold">0</property>
   <property name="duck_attenuation">-12</property>
   <property name="duck_level">0</property>
   <property name="duck_fade_in">1500</property>
   <property name="duck_fade_out">250</property>
   <property name="prefix"/>
   <property name="mlt_service">mix</property>
   <property name="kdenlive_id">mix</property>
   <property name="internal_added">237</property>
   <property name="always_active">1</property>
   <property name="accepts_blanks">1</property>
   <property name="sum">1</property>
  </transition>
  <transition id="transition1">
   <property name="a_track">0</property>
   <property name="b_track">2</property>
   <property name="duck_threshold">0</property>
   <property name="duck_attenuation">-12</property>
   <property name="duck_level">0</property>
   <property name="duck_fade_in">1500</property>
   <property name="duck_fade_out">250</property>
   <property name="prefix"/>
   <property name="mlt_service">mix</property>
   <property name="kdenlive_id">mix</property>
   <property name="internal_added">237</property>
   <property name="always_active">1</property>
   <property name="accepts_blanks">1</property>
   <property name="sum">1</property>
  </transition>
  <transition id="transition2">
   <property name="a_track">0</property>
   <property name="b_track">3</property>
   <property name="compositing">0</property>
   <property name="distort">0</property>
   <property name="rotate_center">0</property>
   <property name="mlt_service">qtblend</property>
   <property name="kdenlive_id">qtblend</property>
   <property name="internal_added">237</property>
   <property name="always_active">1</property>
  </transition>
  <transition id="transition3">
   <property name="a_track">0</property>
   <property name="b_track">4</property>
   <property name="compositing">0</property>
   <property name="distort">0</property>
   <property name="rotate_center">0</property>
   <property name="mlt_service">qtblend</property>
   <property name="kdenlive_id">qtblend</property>
   <property name="internal_added">237</property>
   <property name="always_active">1</property>
  </transition>
  <filter id="filter6">
   <property name="window">75</property>
   <property name="max_gain">20dB</property>
   <property name="channel_mask">-1</property>
   <property name="mlt_service">volume</property>
   <property name="internal_added">237</property>
   <property name="disable">1</property>
  </filter>
  <filter id="filter7">
   <property name="channel">-1</property>
   <property name="mlt_service">panner</property>
   <property name="internal_added">237</property>
   <property name="start">0.5</property>
   <property name="disable">1</property>
  </filter>
 </tractor>
 <chain id="chain0" out="00:01:07.216">
  <property name="length">1612</property>
  <property name="eof">pause</property>
  <property name="resource">Bob le lecteur - Nora Alaoui (partage).mov</property>
  <property name="mlt_service">avformat-novalidate</property>
  <property name="meta.media.nb_streams">2</property>
  <property name="meta.media.0.stream.type">audio</property>
  <property name="meta.media.0.codec.sample_fmt">fltp</property>
  <property name="meta.media.0.codec.sample_rate">48000</property>
  <property name="meta.media.0.codec.channels">2</property>
  <property name="meta.media.0.codec.layout">stereo</property>
  <property name="meta.media.0.codec.name">aac</property>
  <property name="meta.media.0.codec.long_name">AAC (Advanced Audio Coding)</property>
  <property name="meta.media.0.codec.bit_rate">128981</property>
  <property name="meta.attr.0.stream.creation_time.markup">2026-12-08T22:02:05.000000Z</property>
  <property name="meta.attr.0.stream.handler_name.markup">Core Media Audio</property>
  <property name="meta.attr.0.stream.vendor_id.markup">[0][0][0][0]</property>
  <property name="meta.media.1.stream.type">video</property>
  <property name="meta.media.1.stream.frame_rate">24</property>
  <property name="meta.media.1.stream.sample_aspect_ratio">0</property>
  <property name="meta.media.1.codec.width">1280</property>
  <property name="meta.media.1.codec.height">720</property>
  <property name="meta.media.1.codec.rotate">0</property>
  <property name="meta.media.1.codec.pix_fmt">yuv420p</property>
  <property name="meta.media.1.codec.sample_aspect_ratio">0</property>
  <property name="meta.media.1.codec.colorspace">709</property>
  <property name="meta.media.1.codec.color_trc">1</property>
  <property name="meta.media.1.codec.name">hevc</property>
  <property name="meta.media.1.codec.long_name">HEVC (High Efficiency Video Coding)</property>
  <property name="meta.media.1.codec.bit_rate">2346362</property>
  <property name="meta.attr.1.stream.creation_time.markup">2026-12-08T22:02:05.000000Z</property>
  <property name="meta.attr.1.stream.handler_name.markup">Core Media Video</property>
  <property name="meta.attr.1.stream.vendor_id.markup">[0][0][0][0]</property>
  <property name="meta.attr.1.stream.encoder.markup">HEVC</property>
  <property name="meta.attr.major_brand.markup">qt  </property>
  <property name="meta.attr.minor_version.markup">0</property>
  <property name="meta.attr.compatible_brands.markup">qt  </property>
  <property name="meta.attr.creation_time.markup">2026-12-08T22:02:05.000000Z</property>
  <property name="meta.attr.encoder.markup">Lavf63.16.100</property>
  <property name="seekable">1</property>
  <property name="meta.media.sample_aspect_num">1</property>
  <property name="meta.media.sample_aspect_den">1</property>
  <property name="audio_index">0</property>
  <property name="video_index">1</property>
  <property name="vstream">0</property>
  <property name="meta.media.frame_rate_num">24</property>
  <property name="meta.media.frame_rate_den">1</property>
  <property name="meta.media.colorspace">709</property>
  <property name="meta.media.color_trc">1</property>
  <property name="meta.media.has_b_frames">2</property>
  <property name="meta.media.width">1280</property>
  <property name="meta.media.height">720</property>
  <property name="meta.media.aspect_ratio">1</property>
  <property name="meta.media.color_range">mpeg</property>
  <property name="astream">0</property>
  <property name="meta.media.top_field_first">0</property>
  <property name="meta.media.progressive">1</property>
  <property name="kdenlive:folderid">-1</property>
  <property name="kdenlive:id">4</property>
  <property name="kdenlive:control_uuid">{9cb8b384-b080-41c5-bd5c-340663d228ad}</property>
  <property name="mute_on_pause">0</property>
  <property name="kdenlive:clip_type">0</property>
  <property name="kdenlive:file_size">20848303</property>
  <property name="kdenlive:file_hash">a28ba6d33168c9a8d1c3eabe52b58c5c</property>
  <property name="kdenlive:record_start_frame_1">-1</property>
  <property name="kdenlive:record_start_frame">-1</property>
  <property name="kdenlive:kextractor">1</property>
 </chain>
 <playlist id="main_bin">
  <property name="kdenlive:folder.-1.2">Séquences</property>
  <property name="kdenlive:sequenceFolder">2</property>
  <property name="kdenlive:docproperties.audioChannels">2</property>
  <property name="kdenlive:docproperties.binsort">0</property>
  <property name="kdenlive:docproperties.browserurl">C:/Users/2397681/Documents/</property>
  <property name="kdenlive:docproperties.documentid">1796838550133</property>
  <property name="kdenlive:docproperties.enableTimelineZone">0</property>
  <property name="kdenlive:docproperties.enableexternalproxy">0</property>
  <property name="kdenlive:docproperties.enableproxy">0</property>
  <property name="kdenlive:docproperties.externalproxyparams"/>
  <property name="kdenlive:docproperties.generateimageproxy">0</property>
  <property name="kdenlive:docproperties.generateproxy">0</property>
  <property name="kdenlive:docproperties.guidesCategories">[
    {
        "color": "#9b59b6",
        "comment": "Catégorie 1",
        "index": 0
    },
    {
        "color": "#3daee9",
        "comment": "Catégorie 2",
        "index": 1
    },
    {
        "color": "#1abc9c",
        "comment": "Catégorie 3",
        "index": 2
    },
    {
        "color": "#1cdc9a",
        "comment": "Catégorie 4",
        "index": 3
    },
    {
        "color": "#c9ce3b",
        "comment": "Catégorie 5",
        "index": 4
    },
    {
        "color": "#fdbc4b",
        "comment": "Catégorie 6",
        "index": 5
    },
    {
        "color": "#f39c1f",
        "comment": "Catégorie 7",
        "index": 6
    },
    {
        "color": "#f47750",
        "comment": "Catégorie 8",
        "index": 7
    },
    {
        "color": "#da4453",
        "comment": "Catégorie 9",
        "index": 8
    }
]
</property>
  <property name="kdenlive:docproperties.kdenliveversion">26.08.3</property>
  <property name="kdenlive:docproperties.patchversion">1</property>
  <property name="kdenlive:docproperties.previewextension"/>
  <property name="kdenlive:docproperties.previewparameters"/>
  <property name="kdenlive:docproperties.profile">atsc_1080p_2398</property>
  <property name="kdenlive:docproperties.proxyextension"/>
  <property name="kdenlive:docproperties.proxyimageminsize">2000</property>
  <property name="kdenlive:docproperties.proxyimagesize">800</property>
  <property name="kdenlive:docproperties.proxyminsize">1000</property>
  <property name="kdenlive:docproperties.proxyparams"/>
  <property name="kdenlive:docproperties.proxyresize">640</property>
  <property name="kdenlive:docproperties.seekOffset">30000</property>
  <property name="kdenlive:docproperties.sessionid">{708552d1-247a-4982-b2e4-acbb3bd2ff20}</property>
  <property name="kdenlive:docproperties.uuid">{319c208d-34b8-4f8c-9155-21474d06f4e9}</property>
  <property name="kdenlive:docproperties.version">1.1</property>
  <property name="kdenlive:expandedFolders"/>
  <property name="kdenlive:binZoom">4</property>
  <property name="kdenlive:extraBins">project_bin:-1:0</property>
  <property name="kdenlive:documentnotes"/>
  <property name="kdenlive:documentnotesversion">2</property>
  <property name="kdenlive:docproperties.opensequences">{319c208d-34b8-4f8c-9155-21474d06f4e9}</property>
  <property name="kdenlive:docproperties.activetimeline">{319c208d-34b8-4f8c-9155-21474d06f4e9}</property>
  <property name="kdenlive:docproperties.layout">{
    "allDockWidgets": [
        {
            "lastCloseReason": 0,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 11,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": -1,
                "wasFloating": false
            },
            "uniqueName": "timeline"
        },
        {
            "lastCloseReason": 0,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 2,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 0,
                "wasFloating": false
            },
            "uniqueName": "project_bin"
        },
        {
            "lastCloseReason": 2,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 3,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 3,
                "wasFloating": false
            },
            "uniqueName": "library"
        },
        {
            "lastCloseReason": 2,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 12,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 2,
                "wasFloating": false
            },
            "uniqueName": "subtitles"
        },
        {
            "lastCloseReason": 2,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 4,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 2,
                "wasFloating": false
            },
            "uniqueName": "textedit"
        },
        {
            "lastCloseReason": 2,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 12,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 2,
                "wasFloating": false
            },
            "uniqueName": "timeremap"
        },
        {
            "lastCloseReason": 2,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 2,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 2,
                "wasFloating": false
            },
            "uniqueName": "markers"
        },
        {
            "lastCloseReason": 1,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 0,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 0,
                "wasFloating": false
            },
            "uniqueName": "screengrab"
        },
        {
            "lastCloseReason": 2,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 1,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 0,
                "wasFloating": false
            },
            "uniqueName": "audiospectrum"
        },
        {
            "lastCloseReason": 0,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 3,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 0,
                "wasFloating": false
            },
            "uniqueName": "clipmonitor"
        },
        {
            "lastCloseReason": 2,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 4,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 1,
                "wasFloating": false
            },
            "uniqueName": "projectmonitor"
        },
        {
            "lastCloseReason": 0,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 2,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 1,
                "wasFloating": false
            },
            "uniqueName": "clip_properties"
        },
        {
            "lastCloseReason": 2,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 4,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 4,
                "wasFloating": false
            },
            "uniqueName": "notes_widget"
        },
        {
            "lastCloseReason": 2,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 9,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 0,
                "wasFloating": false
            },
            "uniqueName": "media_browser"
        },
        {
            "lastCloseReason": 2,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 10,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 0,
                "wasFloating": false
            },
            "uniqueName": "onlineresources"
        },
        {
            "lastCloseReason": 0,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 12,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 1,
                "wasFloating": false
            },
            "uniqueName": "effect_stack"
        },
        {
            "lastCloseReason": 0,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 2,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": -1,
                "wasFloating": false
            },
            "uniqueName": "effect_list"
        },
        {
            "lastCloseReason": 0,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 2,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": -1,
                "wasFloating": false
            },
            "uniqueName": "transition_list"
        },
        {
            "lastCloseReason": 2,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 849,
                    "width": 905,
                    "x": 16,
                    "y": 82
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 2,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 2,
                "wasFloating": false
            },
            "uniqueName": "undo_history"
        },
        {
            "lastCloseReason": 2,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 12,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 2,
                "wasFloating": false
            },
            "uniqueName": "mixer"
        },
        {
            "lastCloseReason": 2,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 6,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 0,
                "wasFloating": false
            },
            "uniqueName": "vectorscope"
        },
        {
            "lastCloseReason": 2,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 5,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 0,
                "wasFloating": false
            },
            "uniqueName": "waveform"
        },
        {
            "lastCloseReason": 2,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 7,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 0,
                "wasFloating": false
            },
            "uniqueName": "rgb_parade"
        },
        {
            "lastCloseReason": 2,
            "lastPosition": {
                "lastFloatingGeometry": {
                    "height": 0,
                    "width": 0,
                    "x": 0,
                    "y": 0
                },
                "lastOverlayedGeometries": [],
                "placeholders": [
                    {
                        "isFloatingWindow": false,
                        "itemIndex": 8,
                        "mainWindowUniqueName": "KdenliveKDDock"
                    }
                ],
                "tabIndex": 0,
                "wasFloating": false
            },
            "uniqueName": "histogram"
        }
    ],
    "closedDockWidgets": [
        "library",
        "subtitles",
        "textedit",
        "timeremap",
        "markers",
        "screengrab",
        "audiospectrum",
        "clip_properties",
        "notes_widget",
        "media_browser",
        "onlineresources",
        "effect_stack",
        "effect_list",
        "transition_list",
        "undo_history",
        "vectorscope",
        "waveform",
        "rgb_parade",
        "histogram"
    ],
    "floatingWindows": [],
    "mainWindows": [
        {
            "affinities": null,
            "geometry": {
                "height": 1440,
                "width": 2560,
                "x": 855,
                "y": 556
            },
            "isVisible": true,
            "multiSplitterLayout": {
                "frames": {
                    "4625": {
                        "currentTabIndex": 0,
                        "dockWidgets": [
                            "projectmonitor",
                            "textedit",
                            "notes_widget"
                        ],
                        "geometry": {
                            "height": 606,
                            "width": 901,
                            "x": 1655,
                            "y": 0
                        },
                        "id": "4625",
                        "isNull": false,
                        "mainWindowUniqueName": "KdenliveKDDock",
                        "objectName": "projectmonitor",
                        "options": 0
                    },
                    "4722": {
                        "currentTabIndex": 0,
                        "dockWidgets": [
                            "project_bin",
                            "transition_list",
                            "effect_list",
                            "clip_properties",
                            "undo_history"
                        ],
                        "geometry": {
                            "height": 606,
                            "width": 783,
                            "x": 0,
                            "y": 0
                        },
                        "id": "4722",
                        "isNull": false,
                        "mainWindowUniqueName": "KdenliveKDDock",
                        "objectName": "project_bin",
                        "options": 0
                    },
                    "4901": {
                        "currentTabIndex": 0,
                        "dockWidgets": [
                            "mixer",
                            "effect_stack",
                            "timeremap",
                            "subtitles"
                        ],
                        "geometry": {
                            "height": 701,
                            "width": 521,
                            "x": 2035,
                            "y": 606
                        },
                        "id": "4901",
                        "isNull": false,
                        "mainWindowUniqueName": "KdenliveKDDock",
                        "objectName": "mixer",
                        "options": 0
                    },
                    "5037": {
                        "currentTabIndex": 0,
                        "dockWidgets": [
                            "clipmonitor",
                            "library"
                        ],
                        "geometry": {
                            "height": 606,
                            "width": 872,
                            "x": 783,
                            "y": 0
                        },
                        "id": "5037",
                        "isNull": false,
                        "mainWindowUniqueName": "KdenliveKDDock",
                        "objectName": "clipmonitor",
                        "options": 0
                    },
                    "5099": {
                        "currentTabIndex": 0,
                        "dockWidgets": [
                            "timeline"
                        ],
                        "geometry": {
                            "height": 701,
                            "width": 2035,
                            "x": 0,
                            "y": 606
                        },
                        "id": "5099",
                        "isNull": false,
                        "mainWindowUniqueName": "KdenliveKDDock",
                        "objectName": "timeline",
                        "options": 0
                    }
                },
                "layout": {
                    "children": [
                        {
                            "children": [
                                {
                                    "children": [
                                        {
                                            "isContainer": false,
                                            "isVisible": false,
                                            "sizingInfo": {
                                                "geometry": {
                                                    "height": 440,
                                                    "width": 95,
                                                    "x": 0,
                                                    "y": 0
                                                },
                                                "maxSizeHint": {
                                                    "height": 524287,
                                                    "width": 524279
                                                },
                                                "minSize": {
                                                    "height": 90,
                                                    "width": 80
                                                },
                                                "percentageWithinParent": 0.0
                                            }
                                        },
                                        {
                                            "isContainer": false,
                                            "isVisible": false,
                                            "sizingInfo": {
                                                "geometry": {
                                                    "height": 440,
                                                    "width": 103,
                                                    "x": 0,
                                                    "y": 0
                                                },
                                                "maxSizeHint": {
                                                    "height": 524265,
                                                    "width": 524270
                                                },
                                                "minSize": {
                                                    "height": 90,
                                                    "width": 80
                                                },
                                                "percentageWithinParent": 0.0
                                            }
                                        },
                                        {
                                            "guestId": "4722",
                                            "isContainer": false,
                                            "isVisible": true,
                                            "sizingInfo": {
                                                "geometry": {
                                                    "height": 606,
                                                    "width": 783,
                                                    "x": 0,
                                                    "y": 0
                                                },
                                                "maxSizeHint": {
                                                    "height": 524325,
                                                    "width": 524293
                                                },
                                                "minSize": {
                                                    "height": 295,
                                                    "width": 298
                                                },
                                                "percentageWithinParent": 0.306687565308255
                                            }
                                        },
                                        {
                                            "guestId": "5037",
                                            "isContainer": false,
                                            "isVisible": true,
                                            "sizingInfo": {
                                                "geometry": {
                                                    "height": 606,
                                                    "width": 872,
                                                    "x": 783,
                                                    "y": 0
                                                },
                                                "maxSizeHint": {
                                                    "height": 524325,
                                                    "width": 524293
                                                },
                                                "minSize": {
                                                    "height": 238,
                                                    "width": 326
                                                },
                                                "percentageWithinParent": 0.34117032392894464
                                            }
                                        },
                                        {
                                            "guestId": "4625",
                                            "isContainer": false,
                                            "isVisible": true,
                                            "sizingInfo": {
                                                "geometry": {
                                                    "height": 606,
                                                    "width": 901,
                                                    "x": 1655,
                                                    "y": 0
                                                },
                                                "maxSizeHint": {
                                                    "height": 524325,
                                                    "width": 524293
                                                },
                                                "minSize": {
                                                    "height": 487,
                                                    "width": 674
                                                },
                                                "percentageWithinParent": 0.35214211076280044
                                            }
                                        },
                                        {
                                            "isContainer": false,
                                            "isVisible": false,
                                            "sizingInfo": {
                                                "geometry": {
                                                    "height": 440,
                                                    "width": 82,
                                                    "x": 1832,
                                                    "y": 0
                                                },
                                                "maxSizeHint": {
                                                    "height": 524287,
                                                    "width": 524287
                                                },
                                                "minSize": {
                                                    "height": 90,
                                                    "width": 80
                                                },
                                                "percentageWithinParent": 0.0
                                            }
                                        },
                                        {
                                            "isContainer": false,
                                            "isVisible": false,
                                            "sizingInfo": {
                                                "geometry": {
                                                    "height": 440,
                                                    "width": 167,
                                                    "x": 1747,
                                                    "y": 0
                                                },
                                                "maxSizeHint": {
                                                    "height": 524287,
                                                    "width": 524251
                                                },
                                                "minSize": {
                                                    "height": 90,
                                                    "width": 80
                                                },
                                                "percentageWithinParent": 0.0
                                            }
                                        },
                                        {
                                            "isContainer": false,
                                            "isVisible": false,
                                            "sizingInfo": {
                                                "geometry": {
                                                    "height": 440,
                                                    "width": 92,
                                                    "x": 1822,
                                                    "y": 0
                                                },
                                                "maxSizeHint": {
                                                    "height": 524287,
                                                    "width": 524287
                                                },
                                                "minSize": {
                                                    "height": 90,
                                                    "width": 80
                                                },
                                                "percentageWithinParent": 0.0
                                            }
                                        },
                                        {
                                            "isContainer": false,
                                            "isVisible": false,
                                            "sizingInfo": {
                                                "geometry": {
                                                    "height": 440,
                                                    "width": 81,
                                                    "x": 1833,
                                                    "y": 0
                                                },
                                                "maxSizeHint": {
                                                    "height": 524287,
                                                    "width": 524287
                                                },
                                                "minSize": {
                                                    "height": 90,
                                                    "width": 80
                                                },
                                                "percentageWithinParent": 0.0
                                            }
                                        },
                                        {
                                            "isContainer": false,
                                            "isVisible": false,
                                            "sizingInfo": {
                                                "geometry": {
                                                    "height": 508,
                                                    "width": 478,
                                                    "x": 1074,
                                                    "y": 0
                                                },
                                                "maxSizeHint": {
                                                    "height": 523905,
                                                    "width": 523960
                                                },
                                                "minSize": {
                                                    "height": 90,
                                                    "width": 80
                                                },
                                                "percentageWithinParent": 0.0
                                            }
                                        },
                                        {
                                            "isContainer": false,
                                            "isVisible": false,
                                            "sizingInfo": {
                                                "geometry": {
                                                    "height": 508,
                                                    "width": 378,
                                                    "x": 1536,
                                                    "y": 0
                                                },
                                                "maxSizeHint": {
                                                    "height": 524174,
                                                    "width": 524011
                                                },
                                                "minSize": {
                                                    "height": 90,
                                                    "width": 80
                                                },
                                                "percentageWithinParent": 0.0
                                            }
                                        }
                                    ],
                                    "isContainer": true,
                                    "isVisible": false,
                                    "orientation": 1,
                                    "sizingInfo": {
                                        "geometry": {
                                            "height": 606,
                                            "width": 2556,
                                            "x": 0,
                                            "y": 0
                                        },
                                        "maxSizeHint": {
                                            "height": 524325,
                                            "width": 1572879
                                        },
                                        "minSize": {
                                            "height": 487,
                                            "width": 1298
                                        },
                                        "percentageWithinParent": 0.4636572302983933
                                    }
                                },
                                {
                                    "children": [
                                        {
                                            "guestId": "5099",
                                            "isContainer": false,
                                            "isVisible": true,
                                            "sizingInfo": {
                                                "geometry": {
                                                    "height": 701,
                                                    "width": 2035,
                                                    "x": 0,
                                                    "y": 0
                                                },
                                                "maxSizeHint": {
                                                    "height": 524338,
                                                    "width": 524300
                                                },
                                                "minSize": {
                                                    "height": 144,
                                                    "width": 95
                                                },
                                                "percentageWithinParent": 0.7961658841940532
                                            }
                                        },
                                        {
                                            "guestId": "4901",
                                            "isContainer": false,
                                            "isVisible": true,
                                            "sizingInfo": {
                                                "geometry": {
                                                    "height": 701,
                                                    "width": 521,
                                                    "x": 2035,
                                                    "y": 0
                                                },
                                                "maxSizeHint": {
                                                    "height": 524325,
                                                    "width": 524293
                                                },
                                                "minSize": {
                                                    "height": 269,
                                                    "width": 336
                                                },
                                                "percentageWithinParent": 0.2038341158059468
                                            }
                                        }
                                    ],
                                    "isContainer": true,
                                    "isVisible": false,
                                    "orientation": 1,
                                    "sizingInfo": {
                                        "geometry": {
                                            "height": 701,
                                            "width": 2556,
                                            "x": 0,
                                            "y": 606
                                        },
                                        "maxSizeHint": {
                                            "height": 524325,
                                            "width": 1048660
                                        },
                                        "minSize": {
                                            "height": 157,
                                            "width": 252
                                        },
                                        "percentageWithinParent": 0.5363427697016068
                                    }
                                }
                            ],
                            "isContainer": true,
                            "isVisible": false,
                            "orientation": 2,
                            "sizingInfo": {
                                "geometry": {
                                    "height": 1307,
                                    "width": 2556,
                                    "x": 0,
                                    "y": 0
                                },
                                "maxSizeHint": {
                                    "height": 1048650,
                                    "width": 1048660
                                },
                                "minSize": {
                                    "height": 644,
                                    "width": 1298
                                },
                                "percentageWithinParent": 1.0
                            }
                        }
                    ],
                    "isContainer": true,
                    "isVisible": false,
                    "orientation": 1,
                    "sizingInfo": {
                        "geometry": {
                            "height": 1307,
                            "width": 2556,
                            "x": 0,
                            "y": 0
                        },
                        "maxSizeHint": {
                            "height": 16777215,
                            "width": 16777215
                        },
                        "minSize": {
                            "height": 90,
                            "width": 80
                        },
                        "percentageWithinParent": 0.0
                    }
                }
            },
            "normalGeometry": {
                "height": 0,
                "width": 0,
                "x": 0,
                "y": 0
            },
            "options": 0,
            "screenIndex": 0,
            "screenSize": {
                "height": 2160,
                "width": 3840
            },
            "uniqueName": "KdenliveKDDock",
            "windowState": 0
        }
    ],
    "screenInfo": [
        {
            "devicePixelRatio": 1.0,
            "geometry": {
                "height": 2160,
                "width": 3840,
                "x": 0,
                "y": 0
            },
            "index": 0,
            "name": "CB322QK"
        }
    ],
    "serializationVersion": 3
}</property>
  <property name="xml_retain">1</property>
  <entry in="00:00:00.000" out="00:00:00.000" producer="{319c208d-34b8-4f8c-9155-21474d06f4e9}"/>
  <entry in="00:00:00.000" out="00:01:07.216" producer="chain0"/>
 </playlist>
 <tractor id="tractor4" in="00:00:00.000" out="00:00:00.000">
  <property name="kdenlive:projectTractor">1</property>
  <track in="00:00:00.000" out="00:00:00.000" producer="{319c208d-34b8-4f8c-9155-21474d06f4e9}"/>
 </tractor>
</mlt>
]()


[SOURCES.md](https://github.com/user-attachments/files/36112001/SOURCES.md)

# Sources — « Bob le lecteur » (stop motion)
## Musique / Music

| Morceau | Auteur | Licence | Lien |
|---|---|---|---|
| « The Entertainer » (1902, composition de Scott Joplin, domaine public) | Interprétation : Kevin MacLeod | CC BY 4.0 (Creative Commons Attribution 4.0) | https://incompetech.com/music/royalty-free/mp3-royaltyfree/The%20Entertainer.mp3 (page : https://incompetech.com) |

Attribution requise : *"The Entertainer" Kevin MacLeod (incompetech.com) — Licensed under Creative Commons: By Attribution 4.0 License — http://creativecommons.org/licenses/by/4.0/*

## Effets sonores / Sound effects (Wikimedia Commons)

| Utilisé pour | Fichier | Auteur | Licence | Lien |
|---|---|---|---|---|
| Vent fort (scènes extérieures) | Howling wind.ogg | Tvabutzku1234 | CC0 (domaine public) | https://commons.wikimedia.org/wiki/File:Howling_wind.ogg |
| Ambiance vent et neige | 20221229 - Abisko Turiststation at night - Wind and snow.wav | Fabricio Cardenas (Culex) | CC BY-SA 4.0 | https://commons.wikimedia.org/wiki/File:20221229_-_Abisko_Turiststation_at_night_-_Wind_and_snow.wav |
| Pas dans la neige | Crunchy Snow Walking Sound Effect - Human Sounds.opus | Free Sounds Library | CC BY 3.0 | https://commons.wikimedia.org/wiki/File:Crunchy_Snow_Walking_Sound_Effect_-_Human_Sounds.opus |
| « Boing » (sortie de la neige) | Boing raw.ogg | cfork | CC BY 4.0 | https://commons.wikimedia.org/wiki/File:Boing_raw.ogg |
| Atterrissage de saut | Jump Landing (Gravity Sound).mp3 | Gravity Sound | CC BY 4.0 | https://commons.wikimedia.org/wiki/File:Jump_Landing_(Gravity_Sound).mp3 |
| Sifflet / ressort (pirouette, saut) | Slide Pulo Mola.ogg | Rafaeljuliani | CC0 (domaine public) | https://commons.wikimedia.org/wiki/File:Slide_Pulo_Mola.ogg |
| « Whoosh » (plongeon, vol) | Whip-sound.ogg | Mike Koenig | CC BY 3.0 | https://commons.wikimedia.org/wiki/File:Whip-sound.ogg |
| Livres qui tombent | Hardcover books dropped.ogg | stilgar | Domaine public | https://commons.wikimedia.org/wiki/File:Hardcover_books_dropped.ogg |
| Pages qu'on tourne | Turning a page.ogg | planish | Domaine public | https://commons.wikimedia.org/wiki/File:Turning_a_page.ogg |
| Bruits de pages | Book paper pages assorted.ogg | stephan | Domaine public | https://commons.wikimedia.org/wiki/File:Book_paper_pages_assorted.ogg |
| Porte qui grince | Door handle creaking.ogg | stephan | Domaine public | https://commons.wikimedia.org/wiki/File:Door_handle_creaking.ogg |
| Bruit sourd (chute) | Dull thud.ogg | gregoryweir | Domaine public | https://commons.wikimedia.org/wiki/File:Dull_thud.ogg |

Les sons ont été coupés, mixés (volume, fondus) et parfois ralentis pour le film — aucun son n'a été créé à partir de rien.

## Images et animation

- Animation stop motion, maquettes (cabane, neige, intérieur, personnage) et photos : réalisées par Nora Alaoui.
- Application de capture : Stop Motion Studio (filigrane retiré au montage).
- Police des intertitres : Chalkduster (police système macOS).

## Montage

Montage, stabilisation, correction des ombres/scintillement, étalonnage, intertitres animés et mixage audio : réalisés avec FFmpeg et Python (OpenCV), logiciels libres.
