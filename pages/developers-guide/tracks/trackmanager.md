# Using the Track Display Manager 

## Introduction
The TrackDisplayManager (.NET: ```Envitia.MapLink.TrackManager.TSLNTrackDisplayManager```; C++: ```TSLTrackDisplayManager```) provides an easy way to create and display dynamic objects representing real-world entities that frequently change position. Tracks can be styled using application-defined symbols or the APP6 and MIL-STD-2525 military symbology standards.

Each real-world entity is represented in the application by an instance of the Track class:
- .NET: ```Envitia.MapLink.TrackManager.TSLNTrack```
- C++: ```TSLTrack```
The Track class contains information about the entity such as it's position, altitude, heading and velocity. Each track uses one or more Track Symbols (.NET: ```Envitia.MapLink.TrackManager.TSLNTrackSymbol```; C++: ```TSLTrackSymbol```) derived classes to define the appearance of the track at various zoom levels, the appearance of the track's selection indicator (to visually identify when a track will be used for application-defined operations) and the appearance of the track's history trail.

Tracks are associated with a drawing surface using the Track Display Manager (.NET: ```Envitia.MapLink.TrackManager.TSLNTrackDisplayManager```; C++:  ```TSLTrackDisplayManager```). The Track Display Manager acts as a container for a group of tracks within the application, and provides methods for efficiently updating common properties on large numbers of tracks at once. It also provides the capability to record and replay the status of tracks over time, allowing the viewing of the history of the tracks in the Track Display Manager.

When using the Track Display Manager all applications need to perform the following steps:
1. [Create a TrackDisplayManager](#creating-a-trackdisplaymanager)
2. [Associate the TrackDisplayManager with one or more drawing surfaces](#associating-a-trackdisplaymanager-with-a-drawing-surface)
3. [Create a Track object for each real-world entity](#creating-tracks)
4. [Define the visualisation settings for each Track](#track-visualisation)
5. [Add the Track objects to the TrackDisplayManager](#adding-tracks-to-a-trackdisplaymanager)
6. [Set and update the position of the Tracks in the TrackDisplayManager](#setting-track-positions)

## Creating a TrackDisplayManager

A track display manager is created through the create() method on the Track Display Manager class.
- .NET: ```Envitia.MapLink.TrackManager.TSLNTrackDisplayManager.create()```
- C++: ```TSLTrackDisplayManager::create()```

An application can create multiple TrackDisplayManagers if desired. A newly created TrackDisplayManager contains no tracks and is not associated with any drawing surfaces.

This would be configured as follows:

**.NET**
```csharp
Envitia.MapLink.TrackManager.TSLNTrackDisplayManager manager = Envitia.MapLink.TrackManager.TSLNTrackDisplayManager.create();
```
**C++**
```cpp
std::unique_ptr<TSLTrackDisplayManager, TSLDestroyPointer> manager(TSLTrackDisplayManager::create());
```

## Associating a TrackDisplayManager with a drawing surface
In order for tracks in a TrackDisplayManager to be drawn, the TrackDisplayManager must be associated with a drawing surface. This is performed through the TrackDisplayManager.addDrawingSurface() method.
- .NET: ```Envitia.MapLink.TrackManager.TSLNTrackDisplayManager.addDrawingSurface()```
- C++: ```TSLTrackDisplayManager::addDrawingSurface()```

This creates a data layer drawing surface that represents the tracks within the manager and provides access to all of the normal data layer functionality.

A TrackDisplayManager can be associated with more than one drawing surface allowing for different views to be shown of the same set of tracks. When a TrackDisplayManager is associated with multiple drawing surfaces, each drawing surface must use a compatible coordinate system.

This would be configured as follows:

**.NET**
```csharp
int surfaceId = manager.addDrawingSurface(drawingSurface, "trackManagerName");
```
**C++**
```cpp
int surfaceId = manager->addDrawingSurface(m_surface, "TDM1MC1");
```

## Creating Tracks
Each real-world entity the application wishes to display requires a Track (.NET: ```Envitia.MapLink.TrackManager.TSLNTrack```; C++: ```TSLTrack```) object.
These are created through the TrackManager.create() method:
- .NET: ```Envitia.MapLink.TrackManager.TSLNTrack.create()```
- C++: ```TSLTrack::create()```

When creating a track, a TrackPointSymbol (.NET: ```Envitia.MapLink.TrackManager.TSLNTrackPointSymbol```; C++: ```TSLTrackPointSymbol```) must be provided which defines the base rendering for [visualisation of the track](#track-visualisation).

A track must have its position set via the Track.move() method:
- .NET: ```Envitia.MapLink.TrackManager.TSLNTrack.move()```
- C++: ```TSLTrack::move()```

Or, by the TrackDisplayManager.moveTrack() method:
- NET: ```Envitia.MapLink.TrackManager.TSLNTrackDisplayManager.moveTrack()```
- C++: ```TSLTrackDisplayManager::moveTrack()```

Or, to move many tracks at once, the TrackDisplayManager.moveTracks() method:
- .NET: ```Envitia.MapLink.TrackManager.TSLNTrackDisplayManager.moveTracks()```
- C++: ```TSLTrackDisplayManager::moveTracks()```

## Track Visualisation
Each track uses one or more Track Symbol object:
- NET: ```Envitia.MapLink.TrackManager.TSLNTrackSymbol```
- C++: ```TSLTrackSymbol```

Track Symbols define how that track should be drawn. Each symbol represents a level of detail which allows for the visual complexity of a symbol to be altered based on the drawing surface's zoom level. In a simple situation a track may be configured with two levels of detail:
- A complex symbol for display when the view is zoomed in.
- A simple symbol for display when the view is zoomed out.

This would be configured as follows:

**.NET**
```csharp
public Envitia.MapLink.TSLNSymbol createPointSymbol(int symbolIDVal, int colour, int size)
{
  Envitia.MapLink.TSLNRenderingAttributes attribs = new Envitia.MapLink.TSLNRenderingAttributes();
  attribs.symbolStyle = symbolIDVal;
  attribs.symbolColour = colour;
  attribs.symbolSizeFactor = size;
  attribs.symbolSizeFactorUnits = Envitia.MapLink.TSLNDimensionUnits.TSLNDimensionUnitsPixels;
  
  Envitia.MapLink.TSLNSymbol symbol = new Envitia.MapLink.TSLNSymbol(0, 0, 0, 0);
  symbol.setRendering(attribs);
  return symbol;
}

Envitia.MapLink.TrackManager.TSLNTrackPointSymbol lowDetail = Envitia.MapLink.TrackManager.TSLNTrackPointSymbol.create();
Envitia.MapLink.TSLSymbol greenDot = createPointSymbol(1, 25.0, Color.Green); // Display as a green dot
lowDetail.addSymbolEntity(greenDot, false);

// By default maximumResolution is set such that there is no upper limit to when the symbol will be shown so this
// does not need to be set for the low detail symbol

Envitia.MapLink.TrackManager.TSLNTrackPointSymbol highDetail = Envitia.MapLink.TrackManager.TSLNTrackPointSymbol.create();
Envitia.MapLink.TSLNSymbol redAeroplane = createPointSymbol(6002, 35.0, Color.Red)); // Display as a red aeroplane
highDetail.addSymbolEntity(redAeroplane, false);

// Only show this symbol up to 10,000 MU per pixel, otherwise show the other symbol
highDetail.maximumResolution( 10000.0 ); 

Envitia.MapLink.TrackManager.TSLNTrack track = Envitia.MapLink.TrackManager.TSLNTrack.create(highDetail);
track.addSymbol( lowDetail );
```

**C++**
```cpp
TSLSymbol* createPointSymbol(int symbolIDVal, int symbolSize, TSLRGBA colour)
{
  TSLRenderingAttributes attribs;
  attribs.m_symbolStyle = symbolIDVal;
  attribs.m_symbolColour = colour.composeRGB();
  attribs.m_symbolSizeFactor = symbolSize;
  attribs.m_symbolSizeFactorUnits = TSLDimensionUnitsPixels;
  
  TSLSymbol * symbol = TSLSymbol::create(0, 0, 0);
  symbol->setRendering(attribs);
  return symbol;
}

std::unique_ptr<TSLTrackPointSymbol, TSLReleasePointer> lowDetail(TSLTrackPointSymbol::create());
std::unique_ptr<TSLSymbol, TSLDestroyPointer> greenDot(createPointSymbol(1, 25.0, TSLRGBA(0x00, 0xff, 0x00, 0xff))); // Display as a green dot
lowDetail->addSymbolEntity(greenDot);

// By default maximumResolution is set such that there is no upper limit to when the symbol will be shown so this
// does not need to be set for the low detail symbol

std::unique_ptr<TSLTrackPointSymbol, TSLReleasePointer> highDetail(TSLTrackPointSymbol::create());
std::unique_ptr<TSLSymbol, TSLDestroyPointer> redAeroplane(createPointSymbol(6002, 35.0, TSLRGBA(0xff, 0x00, 0x00, 0xff))); // Display as a red aeroplane
highDetail->addSymbolEntity(redAeroplane);

// Only show this symbol up to 10,000 MU per pixel, otherwise show the other symbol
highDetail->maximumResolution( 10000.0 ); 

std::unique_ptr<TSLTrack, TSLReleasePointer> track(TSLTrack::create(highDetail));
track->addSymbol( lowDetail );
```

At runtime the symbol displayed for each track will then automatically change based on the viewing resolution of the associated drawing surface.

![Track level of detail switching](images/track_lod.png)

A track can have as many levels of detail as required, and each level of detail can use a different type of symbol. A single Track Symbol instance can be shared by multiple tracks when the tracks require identical rendering at a given level of detail.


## Point Symbols

Track Point Symbols are the basic type of track symbol.
- .NET: ```Envitia.MapLink.TrackManager.TSLNTrackPointSymbol```
- C++: ```TSLNTrackPointSymbol```

The Track Point Symbol consists of one or more MapLink entities, all of which will be drawn in the order specified.
This allows for complex symbols to be built up from a set of component parts. MapLink comes with hundreds of pre-configured symbols for a wide variety of scenarios. Applicaton-specific symbols can be created by:
- Using Symbol Studio to create a tmf symbol and adding it to config/symbols/tslsymbolsuser.dat
- Adding custom raster symbols to config/symbols/tslsymbolsuser.dat
- Providing application-defined entities to a point symbol at runtime

![Examples of Point Symbols](images/pointsymbols.png)

## Selection Symbols
Selection symbols represent an additional symbol which will be drawn when a track has been marked as 'selected'. These symbols may be drawn as a replacement for the track symbol or as an additional symbol on top.

This functionality is usually used to indicate that a track has been 'clicked' by the user, or to otherwise highlight it out of a larger set of tracks.

Any track symbol may be used as a selection symbol but typically a point symbol is used.

Selection symbols are set using the Track Point Symbol's selectionSymbol() method.
- .NET: ```Envitia.MapLink.TrackManager.TSLNTrackPointSymbol.selectionSymbol()```
- C++: ```TSLTrackPointSymbol::selectionSymbol()```

This means that each level of detail in a track can use a different selection symbol.  This allows the selection symbol to be resized/changed relative to the track symbol in situations where a track has multiple levels of detail.

![A track using a white box as a selection symbol](images/selection_symbols.png)

This would be configured as follows:

**.NET**
```csharp
// Create a point symbol to be used as the selection symbol
Envitia.MapLink.TrackManager.TSLNTrackPointSymbol selectionSymbol = createPointSymbol( 3, Color.Red, 80);

// Set the selection symbol on the track's point symbol
// The selection behaviour specifies whether the track's visualisation should be replaced when selected, or whether the selection symbol should be drawn in addition to the normal track symbol.
trackSymbol.selectionSymbol(selectionSymbol, Envitia.MapLink.TrackManager.TSLNTrackSymbol.SelectionBehaviourAdditional);
```

**C++**
```cpp
std::unique_ptr< TSLTrackSelectionSymbol, TSLReleasePointer> selectionSymbol(TSLTrackSelectionSymbol::create());
selectionSymbol->symbolID(3);
selectionSymbol->size(80);
selectionSymbol->sizeUnits(TSLDimensionUnitsPixels);
selectionSymbol->colour(0x000000ff);

trackSymbol->selectionSymbol(selectionSymbol, TSLTrackSymbol::SelectionBehaviourAdditional);
```

The second argument to selectionSymbol specifies whether the selection symbol should replace or display in addition to the default symbol.

## History Symbols
History symbols are used to show the path a track has taken over time. In order for them to be drawn they must be enabled on the TrackDisplayManager containing the track using the historyPointsVisible() method.
- .NET: ```Envitia.MapLink.TrackManager.TSLNTrackDisplayManager.historyPointsVisible()```
- C++: ```TSLTrackDisplayManager::historyPointsVisible()```

The distance between history points is set using the historyPointDistance() method:
- .NET: ```Envitia.MapLink.TrackManager.TSLNTrackDisplayManager.historyPointDistance()```
- C++: ```TSLTrackDisplayManager::historyPointDistance()```

The number of history points to remember for each track and the visualisation type must also be set using the numHistoryPoints() method:
- .NET: ```Envitia.MapLink.TrackManager.TSLNTrackDisplayManager.numHistoryPoints()```
- C++: ```TSLTrackDisplayManager::numHistoryPoints()```

The visualisation type must be set using the historyPointType() method:
- .NET: ```Envitia.MapLink.TrackManager.TSLNTrackDisplayManager.historyPointType()```
- C++: ```TSLTrackDisplayManager::historyPointType()```

There are two types of history symbols, defined by the TrackDisplayManager.HistoryPointType enumeration (.NET: ```Envitia.MapLink.TrackManager.TSLNTrackDisplayManager.HistoryPointType```; C++: ```TSLTrackDisplayManager::HistoryPointType```).

Square history points are extremely efficient to draw but only allow control over the colour of the point, set on the Track.historyPointColour(). Symbol history points are defined by a single identifier from the symbol configuration file in the same way as selection symbols and point symbols, allowing more control over their appearance at the cost of drawing performance.

![Square history points showing a track's path over time](images/history_points.png)

This would be configured as follows:

**.NET**
```csharp
// Keep 20 seconds of history
manager.historicDataExpiry(20);
manager.historyPointType(Envitia.MapLink.TrackManager.TSLNTrackDisplayManager.HistoryPointType.HistoryPointTypeSquare);
manager.historyPointDistance(50000);
manager.numHistoryPoints(4);

Envitia.MapLink.TrackManager.TSLNTrackHistorySymbol historySymbol = Envitia.MapLink.TrackManager.TSLNTrackHistorySymbol.create();
historySymbol.colour(Color.FromArgb(0xff, 0xff, 0x00, 0xff));
historySymbol.size(35);
historySymbol.sizeUnits(Envitia.MapLink.TSLNDimensionUnitsPixels);
historySymbol.symbolID(1);
manager.historyPointSymbol(historySymbol);
manager.historyPointsVisible(true);
```

**C++**
```cpp
// Keep 20 seconds of history
manager->historicDataExpiry(20);
manager->historyPointType(TSLTrackDisplayManager::HistoryPointTypeSquare);
manager->historyPointDistance(50000);
manager->numHistoryPoints(4);

std::unique_ptr<TSLTrackHistorySymbol, TSLReleasePointer> historySymbol(TSLTrackHistorySymbol::create());
historySymbol->colour(0xff00ffff);
historySymbol->size(35);
historySymbol->sizeUnits(TSLDimensionUnitsPixels);
historySymbol->symbolID(1);
manager->historyPointSymbol(historySymbol);
track->historyPointsVisible(TrackTests::surfaceID, true);
```

## Heading Indicators
Tracks may optionally be shown with a heading indicator. For point symbols this is a simple line that shows the heading of the track as set through the Track.heading() method (.NET: ```Envitia.MapLink.TrackManager.TSLNTrack.heading()```; C++: ```TSLTrack::heading()```). The visibility, colour and length of the heading indicators can be set on a per-track basis.

This would be configured as follows:

**.NET**
```csharp
track1.headingIndicatorVisible(true);
track1.headingIndicatorLength(100, Envitia.MapLink.TSLNDimensionUnitsPixels);
track1.heading(50);

track2.headingIndicatorVisible(false);
```

**C++**
```cpp
track1->headingIndicatorVisible();
track1->headingIndicatorLength(100, TSLDimensionUnitsPixels);
track1->heading(50);

track2->headingIndicatorVisible(false);
```

## Adding Tracks to a TrackDisplayManager
Once a track has been created it must be added to a TrackDisplayManager through the TrackDisplayManager.addTrack() method in order for the track to be displayed:
- .NET: ```Envitia.MapLink.TrackManager.TSLNTrackDisplayManager.addTrack()```
- C++: ```TSLTrackDisplayManager::addTrack()```

A unique identifier for the track must be provided which is used to identify the track to other methods on the TrackDisplayManager. This identifier also controls the order that tracks in the manager will be drawn in. Tracks with a lower identifier will be drawn after those with a higher identifier.

This would be configured as follows:

**.NET**
```csharp
manager.addTrack(trackNumber, track);
```

**C++**
```cpp
manager->addTrack(trackNumber, track);
```
> The same track should not be added to more than one TrackDisplayManager.

## Setting Track Positions
As Tracks usually represent dynamic objects, it is usually necessary to frequently update their positions. As a minimum, for a track to appear in the correct position, it must have its position set using one of the following methods:

**.NET**
- ```Envitia.MapLink.TrackManager.TSLNTrack.move()```
- ```Envitia.MapLink.TrackManager.TSLNTrackDisplayManager.moveTrack()```
- ```Envitia.MapLink.TrackManager.TSLNTrackDisplayManager.moveTracks()```

**C++**
- ```TSLTrack::move()```
- ```TSLTrackDisplayManager::moveTrack()```
- ```TSLTrackDisplayManager::moveTracks()```

TrackDisplayManager::moveTracks() is the most efficient method for updating the positions of many tracks at the same time:

**.NET**
```csharp
uint[] trackNumbers = new uint[updatedTracksInformation.Count];
double[] latitudes = new double[updatedTracksInformation.Count];
double[] longitudes = new double[updatedTracksInformation.Count];
int index = 0;
foreach (var it in updatedTracksInformation)
{
  trackNumbers[index] = it.Value.id;
  latitudes[index] = it.Value.lat;
  longitudes[index] = it.Value.lon;
  
  ++index;
}
trackManager.moveTracks(trackNumbers, latitudes, longitudes);
```

**C++**
```cpp
TSLTrack::TrackID trackNumbers[] = new TSLTrack::TrackID[updatedTracksInformation.Count];
double latitudes[] = new double[updatedTracksInformation.Count];
double longitudes[] = new double[updatedTracksInformation.Count];
int index = 0;
for (auto it: updatedTracksInformation)
{
  trackNumbers[index] = it->id;
  latitudes[index] = it->lat;
  longitudes[index] = it->lon;
  
  ++index;
}
trackManager.moveTracks(updatedTracksInformation.Count, trackNumbers, latitudes, longitudes);
```

## Decluttering Tracks
Tracks can be decluttered using the standard decluttering mechanism from the drawing surface using the setDeclutterStatus() method. Unlike other types of layers, it is up to the application to define the types of features that exist for the track's data layer using the addFeatureRendering() method. Tracks can then be assigned one of the created feature types using either:
- the Track.featureName() method (.NET: ```Envitia.MapLink.TrackManager.TSLNTrack.featureName()```; C++: ```TSLTrack::featureName()```)
- or the Track.featureID() method (.NET: ```Envitia.MapLink.TrackManager.TSLNTrack.featureID()```; C++: ```TSLTrack::featureID()```).

> Note that in order to set a track's feature type by name the track must first have been added to the TrackDisplayManager which has that feature defined in its associated data layer.

Once tracks have been assigned a feature type, decluttering that feature will inhibit the display any tracks of that feature type. Alternatively tracks can be hidden on an individual basis through the Track.visible() method. The track layer can be turned on and off entirely via the DataLayerProperties object through the layer properties.

## Picking Tracks
Identifying tracks at a specific screen location is performed using the drawing surface's standard picking mechanism. Picking on the data layer associated with a TrackDisplayManager will return the tracks at the requested position. These can then be used in subsequent operations, such as marking the tracks as selected.

## Storing and Viewing Track History
The TrackDisplayManager can be asked to record changes to the state of its tracks (such as position and appearance) over time, and roll back the display of tracks to a previous point in time. To allow for this, the TrackDisplayManager has two distinct concepts of time:
- Current time, which represents the most up to date information about the tracks. Modifications to tracks such as changing their position or heading, always change the track state at the current time and not at the time currently being displayed by the manager.
- Display time, which represents the point in time currently being displayed by the TrackDisplayManager. This may either be the same as the current time, or some time in the past.

By default the TrackDisplayManager does not record the history of tracks. To enable history recording the manager must first be told how long history data should be kept for using the TrackDisplayManager.historicDataExpiry() method (.NET: ```Envitia.MapLink.TrackManager.TSLNTrackDisplayManager.historicDataExpiry()```; C++: ```TSLTrackDisplayManager::historicDataExpiry()```). Then, each time tracks are updated the manager should be informed of the time each track update should be stored for using the TrackDisplayManager.currentTime() method (.NET: ```Envitia.MapLink.TrackManager.TSLNTrackDisplayManager.currentTime()```; C++: ```TSLTrackDisplayManager::currentTime()```). Updating a track without also changing the current time in the TrackDisplayManager will overwrite the current value of the updated field(s), therefore a typical application's track update method should work as follows:

**.NET**
```csharp
void TrackUpdater::updateTracks( TSLNTrackDisplayManager manager )
{
  manager.currentTime( getUpdateTime() ); // getUpdateTime() is an application function that returns the time the track positions apply to

  // All updates are recorded against the current time set on the manager
  manager.moveTracks( numTracks, trackIDs, latitudes, longitudes );
  manager.updateTrackLabels( numTracks, trackIDs, velocities, headings, altitudes );
}
```

**C++**
```cpp
void TrackUpdater::updateTracks( TSLTrackDisplayManager *manager )
{
  manager->currentTime( getUpdateTime() ); // getUpdateTime() is an application function that returns the time the track positions apply to

  // All updates are recorded against the current time set on the manager
  manager->moveTracks( numTracks, trackIDs, latitudes, longitudes );
  manager->updateTrackLabels( numTracks, trackIDs, velocities, headings, altitudes );
}
```

In order to make the TrackDisplayManager display the state of tracks in the past the TrackDisplayManager.displayTime() method is used (.NET: ```Envitia.MapLink.TrackManager.TSLNTrackDisplayManager.displayTime()```; C++: ```TSLTrackDisplayManager::displayTime()```).

This will cause the tracks within the manager to revert to the position and appearance that they had at that time. When viewing historical track information many query functions such as latitude, longitude, heading and velocity on the Track class will return the values for the track at the active *display* time rather than the *current* time.

The Track also provides methods to access information about the track at the current time regardless of the active display time. These methods are prefixed with 'current'. Therefore it is not necessary to reset the display time in the TrackDisplayManager in order to access information about tracks at the current time.

The visualisation settings of a track are not tracked across time, thus the values set on a track will apply regardless of the active display time. This includes visibility, selection status, heading indicator, history point, and the track symbol itself. Only the track's attribute such as position, altitude, and speed are tracked as part of the history data.

The memory usage when recording track history is minimised, by only storing the individual position/appearance values which have changed. 
However if data is stored for a long time, and very frequent updates are made to a lot of objects, the application may use a significant amount of memory.


## Creating Custom Symbols
If the set of symbols provided with the drawing surface are not sufficient, new symbols can be created and used as point or history symbols. New symbols can either be a raster (such as a PNG) or a vector symbol created in Symbol Studio (a Windows application that is installed with MapLink Studio). New symbols need to be added to the symbol resource file, at which point they can be referenced by their identifier in the same way as the provided symbols.

The colour specified on the point symbol, selection symbol and history symbols will replace the *overrideable colour* defined in Symbol Studio.

## Special Text Fields in Custom Symbols
When creating custom symbols, there are a number of special text strings that can be used which will automatically be replaced at runtime by the value of a property from the track(s) using the symbol. This is referred to as *text replacement* or *text substitution* in the Symbol Studio documentation.

The following special text strings are defined for custom symbols when used as a point symbol.

Text String | Corresponding Track Property
------------|-----------------------------
__TN | Name
__TH | Heading
__TA | Altitude
__TV | Velocity

This text replacement functionality is also available for any text entity contained within a point symbol. The application may add any required attributes through the track class, which can then be displayed as part of the track's visualisation.
