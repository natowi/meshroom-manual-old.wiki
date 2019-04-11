\---meshroom-develop
    |   .gitignore
    |   .travis.yml
    |   appveyor.yml
    |   CHANGES.md
    |   CMakeLists.txt
    |   COPYING.md
    |   dev_requirements.txt
    |   Dockerfile
    |   INSTALL.md
    |   LICENSE-MPL2.md
    |   README.md
    |   requirements.txt
    |   setup.py
    |   setupInitScriptUnix.py
    |
    +---bin
    |       meshroom_compute
    |       meshroom_newNodeType
    |       meshroom_photogrammetry
    |       meshroom_statistics
    |       meshroom_status
    |       meshroom_submit
    |
    +---docker
    |       qt-installer-noninteractive.qs
    |
    +---docs
    |   \---logo
    |           banner-meshroom.png
    |           logo-meshroom-128.png
    |
    +---meshroom
    |   |   multiview.py
    |   |   __init__.py
    |   |
    |   +---common
    |   |       core.py
    |   |       qt.py
    |   |       __init__.py
    |   |
    |   +---core
    |   |       attribute.py
    |   |       desc.py
    |   |       exception.py
    |   |       graph.py
    |   |       node.py
    |   |       pyCompatibility.py
    |   |       stats.py
    |   |       submitter.py
    |   |       __init__.py
    |   |
    |   +---nodes
    |   |   |   __init__.py
    |   |   |
    |   |   \---aliceVision
    |   |           CameraCalibration.py
    |   |           CameraInit.py
    |   |           CameraLocalization.py
    |   |           CameraRigCalibration.py
    |   |           CameraRigLocalization.py
    |   |           ConvertSfMFormat.py
    |   |           DepthMap.py
    |   |           DepthMapFilter.py
    |   |           ExportAnimatedCamera.py
    |   |           ExportColoredPointCloud.py
    |   |           ExportMaya.py
    |   |           FeatureExtraction.py
    |   |           FeatureMatching.py
    |   |           ImageMatching.py
    |   |           ImageMatchingMultiSfM.py
    |   |           KeyframeSelection.py
    |   |           MeshDecimate.py
    |   |           MeshDenoising.py
    |   |           MeshFiltering.py
    |   |           Meshing.py
    |   |           MeshResampling.py
    |   |           PrepareDenseScene.py
    |   |           Publish.py
    |   |           SfMAlignment.py
    |   |           SfMTransform.py
    |   |           StructureFromMotion.py
    |   |           Texturing.py
    |   |           __init__.py
    |   |
    |   +---submitters
    |   |       simpleFarmConfig.json
    |   |       simpleFarmSubmitter.py
    |   |       __init__.py
    |   |
    |   \---ui
    |       |   app.py
    |       |   commands.py
    |       |   graph.py
    |       |   palette.py
    |       |   reconstruction.py
    |       |   utils.py
    |       |   __init__.py
    |       |   __main__.py
    |       |
    |       +---components
    |       |       edge.py
    |       |       filepath.py
    |       |       scene3D.py
    |       |       __init__.py
    |       |
    |       +---img
    |       |       GitHub-Mark-Light-32px.png
    |       |       meshroom-tagline-vertical.svg
    |       |       meshroom.ico
    |       |       meshroom.svg
    |       |
    |       \---qml
    |           |   AboutDialog.qml
    |           |   DialogsFactory.qml
    |           |   LiveSfmView.qml
    |           |   main.qml
    |           |   WorkspaceView.qml
    |           |
    |           +---Controls
    |           |       FloatingPane.qml
    |           |       Group.qml
    |           |       MessageDialog.qml
    |           |       Panel.qml
    |           |       qmldir
    |           |       SearchBar.qml
    |           |
    |           +---GraphEditor
    |           |       AttributeEditor.qml
    |           |       AttributeItemDelegate.qml
    |           |       AttributePin.qml
    |           |       common.js
    |           |       CompatibilityBadge.qml
    |           |       CompatibilityManager.qml
    |           |       Edge.qml
    |           |       GraphEditor.qml
    |           |       GraphEditorSettings.qml
    |           |       Node.qml
    |           |       NodeChunks.qml
    |           |       NodeEditor.qml
    |           |       NodeLog.qml
    |           |       qmldir
    |           |
    |           +---ImageGallery
    |           |       ImageBadge.qml
    |           |       ImageDelegate.qml
    |           |       ImageGallery.qml
    |           |       IntrinsicsIndicator.qml
    |           |       qmldir
    |           |       SensorDBDialog.qml
    |           |
    |           +---MaterialIcons
    |           |       MaterialIcons-Regular.ttf
    |           |       MaterialIcons.qml
    |           |       MaterialLabel.qml
    |           |       MaterialToolButton.qml
    |           |       qmldir
    |           |
    |           +---Utils
    |           |       Colors.qml
    |           |       Filepath.qml
    |           |       format.js
    |           |       qmldir
    |           |       request.js
    |           |       Scene3DHelper.qml
    |           |       SortFilterDelegateModel.qml
    |           |
    |           +---Viewer
    |           |       ImageMetadataView.qml
    |           |       qmldir
    |           |       Viewer2D.qml
    |           |
    |           \---Viewer3D
    |               |   AlembicLoader.qml
    |               |   DefaultCameraController.qml
    |               |   DepthMapLoader.qml
    |               |   Grid3D.qml
    |               |   Inspector3D.qml
    |               |   Locator3D.qml
    |               |   MaterialSwitcher.qml
    |               |   MediaCache.qml
    |               |   MediaLibrary.qml
    |               |   MediaLoader.qml
    |               |   MediaLoaderEntity.qml
    |               |   qmldir
    |               |   TrackballGizmo.qml
    |               |   Viewer3D.qml
    |               |   Viewer3DSettings.qml
    |               |
    |               \---Materials
    |                   |   WireframeEffect.qml
    |                   |   WireframeMaterial.qml
    |                   |
    |                   \---shaders
    |                           robustwireframe.frag
    |                           robustwireframe.geom
    |                           robustwireframe.vert
    |
    \---tests
        |   test_compatibility.py
        |   test_graph.py
        |   test_invalidation.py
        |   test_model.py
        |   test_multiviewPipeline.py
        |   __init__.py
        |
        \---nodes
            |   __init__.py
            |
            \---test
                    appendFiles.py
                    appendText.py
                    ls.py
                    __init__.py
