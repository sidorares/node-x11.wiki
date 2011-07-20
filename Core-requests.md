    CreateWindow(winId, parentId, x, y, width, height, borderWidth, visual, class, createWindowAdditionalValues)
    MapWindow(winId)
    UnmapWindow(winId)
    CreateGC(gcId, drawableId, createGCAdditionalValues)
    InternAtom(string, callback(atomId))
    GetAtomName(atomId, callback(string))
    PolyFillRectangle
    PolyPoint
    PolyLine
    PolyText8
    QueryExtension(callback(extDescription))
    ListExtensions(callback(stringArray))
    QueryPointer(winId)
    PutImage(format, drawable, gc, width, height, dstX, dstY, leftPad, depth, dataBuffer)