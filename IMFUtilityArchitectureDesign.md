<img src="media/image1.jpeg" width="159" height="48" />

Architecture Design Specification

<img src="media/image2.png" width="197" height="281" />Netflix IMF Utility (DPP and iTunes format)

Version 1.0

Revision History
----------------

| Date         | Revision Type | Revision \# | Comments | Initials |
|--------------|---------------|-------------|----------|----------|
| *08/29/2016* | *Major*       | *1*         |          | *GG*     |
|              |               |             |          |          |
|              |               |             |          |          |
|              |               |             |          |          |
|              |               |             |          |          |
|              |               |             |          |          |
|              |               |             |          |          |

Contents
--------

[Revision History 2](#revision-history)

[Contents 3](#contents)

[1 Overview 4](#overview)

[1.1 Document’s Purpose 4](#documents-purpose)

[1.2 Product Purpose 4](#product-purpose)

[1.3 Assumptions and Limitations 4](#assumptions-and-limitations)

[1.4 Source Code 4](#source-code)

[2 Common Architecture 5](#common-architecture)

[2.1 Separating Common logic and Configurable conversion 5](#separating-common-logic-and-configurable-conversion)

[2.2 Common IMF processing Workflow for all formats 6](#_Toc460259195)

[2.3 Command Line Interface 7](#command-line-interface)

[2.4 Config.xml 8](#_Toc460259197)

[2.5 Conversion.xml 10](#_Toc460259198)

[2.6 Program Language 15](#program-language)

[2.7 XML Schema and Referenced XML files 15](#xml-schema-and-referenced-xml-files)

[3 DPP Architecture 16](#dpp-architecture)

[3.1 User Input 16](#_Toc460259202)

[3.2 External Tools 16](#external-tools)

[3.3 Workflow 17](#workflow)

[4 iTunes Architecture 18](#itunes-architecture)

[4.1 User Input 18](#_Toc460259206)

[4.2 External Tools 19](#external-tools-1)

[4.3 Workflow 19](#workflow-1)

[4.4 Video Format List 19](#_Toc460259209)

[4.5 Chapters.xml 20](#_Toc460259210)

[4.6 Audiomap.xml 21](#_Toc460259211)

Overview
========

<span id="_Ref241504609" class="anchor"><span id="_Toc260829915" class="anchor"></span></span>

Document’s Purpose
------------------

The document is intended to specify the architecture design for software product IMF Utility with format plugins for DPP and iTunes.

Product Purpose
---------------

-   Have some basic IMF media conversion utilities built to handle flat file creation from a specified CPL within the IMF package.

-   These utilities will end up in the open source domain, and use of the FFmpeg project as the transcoder is appropriate for this case.

-   Conversion will be one way from IMF to specific flat file formats.

Assumptions and Limitations
---------------------------

-   DPP and iTunes format only

-   FFmpeg will be used as much as possible
    FFmpeg is not extended with formats

-   BMXLib will be used for DPP generation

-   Netflix IMF verification tool (Photon) will be used

-   IMF App2 (2e) is used (JPEG2000 and uncompressed video)

-   TTML subtitles (data essence) only are converted to STL (DPP) or iTT (iTunes). Ancillary essences are not transcoded.

-   Linux is the main platform

Source Code
-----------

Source code can be found at [GitHub repository](https://github.com/DSRCorporation/imf-conversion).

Common Architecture
===================

The section defines common architecture of IMF Utility applicable for all formats.

Separating Common logic and Configurable conversion
---------------------------------------------------

-   IMF Utility contains business logic common for all formats and related to IMF processing, while conversion and transformation (specific for each format) is performed by external tools.

-   The business logic common for all formats and related to IMF processing (see Section 2.2):

    -   reading input parameters

    -   validating CPL (using external Photon tool)

    -   analyzing CPL (a sequence of segments/resources to generate the output virtual track)

    -   executing conversion operations using external tools

-   A sequence of actions to be performed for conversion is specific for each format and contained in a special **conversion.xml** file (see Section 2.5).

    -   In what follows each single action specified in conversion.xml is denoted by **Conversion Operation.**

    -   Each Conversion Operation is a call of an external tool responsible for conversion.

    -   Each Conversion Operation is actually a template with **Template Parameters** specific for each operation and format. The Template Parameters are replaced by real values by the Utility (see Section 2.5.1)

    -   It’s possible to configure in conversion.xml how Conversion Operations are executed (see Section 2.5.3)

        -   once or for each segment

        -   subsequently or in a pipeline

-   Separating common business logic and format-specific conversion has the following advantages:

    -   Simplifies support of new formats

        -   Example: supporting XDCAM in future

    -   Allows managing conversion logic specific for each format easily

        -   Example: maintain both DPP and XDCAM independently

    -   Allows controlling transformation steps (Conversion Operations)

        -   Example: change what actions and in what sequence are required for conversion to DPP

    -   Allows controlling what external tools are used at each step

        -   Example: use FFmpeg or an external encoder for encoding

    -   Allows supporting new external tools

        -   Example: OS X native codecs instead FFmpeg codecs

    -   Simplifies support and maintenance of the utility

<table>
<thead>
<tr class="header">
<th><img src="media/image3.png" width="336" height="265" /><br />
Pic.1: Separating business logic and conversion (abstract)</th>
<th><img src="media/image4.png" width="216" height="260" /><br />
Pic.2: Separating business logic and conversion (example)</th>
</tr>
</thead>
<tbody>
</tbody>
</table>

<span id="_Ref460227129" class="anchor"><span id="_Toc460259195" class="anchor"></span></span>Common IMF processing Workflow for all formats
--------------------------------------------------------------------------------------------------------------------------------------------

<img src="media/image5.png" width="645" height="739" />

1.  Analyze **conversion.xml** containing Conversion Operations to be called for transcoding (see Section 2.5)

2.  Analyze input IMP and CPL

3.  Validate input IMP and CPL using an external tool (a wrapper for Netflix Photon)

4.  For each video resource from each CPL’s segment:

    -   find a corresponding video essence

    -   get start time and duration (in edit units)

    -   convert edit units to timestamps

    -   =&gt; (video\_i, startTime\_i, duration\_i)

5.  For each audio resource from each CPL’s segment:

    -   find a corresponding audio essence

    -   get start time and duration (in edit units)

    -   convert edit units to timestamps

    -   =&gt; (audio\_i, startTime\_i, duration\_i)

6.  For each subtitle (data) resource from each CPL’s segment:

    -   find a corresponding data essence

    -   get start time and duration (in edit untis)

    -   convert edit units to timestamps

    -   =&gt; (subtitles\_i, startTime\_i, duration\_i)

7.  Get the information about source parameters for video and audio (for example, fps, size, audio sample rate, audio channel layout etc.)

8.  Compare source parameters (for example, aspect\_ratio, fps, etc.) with the destination ones. If they don’t match, check whether we can perform conversion (it’s specified in input **config.xml**, see Section 2.4).

9.  Format-specific business logic if needed.

10. Find an appropriate configuration depending on the format and input

11. Create a Dynamic Context based on source parameters and data from conversion.xml. The dynamic context will be used to fill Conversion Operation Template Parameters (see Section 2.5.1)

12. Sequentially execute all Conversion Operations from the conversion configuration.
    For each Conversion Operation (which is actually a template) replace all Template Parameters with actual values from Dynamic Context (see Section 2.5.1)

13. Format-specific business logic if needed.

Command Line Interface
----------------------

Usage:

-   &lt;IMF Utility&gt; &lt;format&gt; \[common options\] \[format options\]

Arguments:

-   format:

    -   sets a format for conversion

    -   possible values

        -   dpp

        -   itunes

    -   mandatory

Common options:

-   --imp &lt;string&gt;:

    -   location of an input IMF package

    -   the IMF Package is a directory containing the following:

        -   ASSETMAP.xml

        -   PKL.xml

        -   one or more complete CPLs

        -   essence track files

    -   IMF package must be complete (it will be validated by the Utility). It means that all of the asset references of all the CPLs described in the IMP are also contained in the IMP

    -   can be redefined in config.xml

    -   mandatory in “convert” (default) mode

-   --cpl &lt;string&gt;:

    -   CPL location within the input IMP

    -   location of a CPL file within the IMF Package directory (--imp)

    -   the specified CPL file will be used for flat file creation.

    -   mandatory in “Transcode” (default) mode

    -   can be redefined in config.xml

-   –c, --config:

    -   config.xml file location (see Section 2.4)

    -   mandatory in “convert” (default) mode

-   -w, --working-dir:

    -   a path to the working directory where conversion is performed and output flatten file(s) are placed

    -   if the directory doesn't exist, it will be created

    -   mandatory in “Transcode” (default) mode

    -   can be redefined in config.xml

-   -l,--log-level:

    -   log level

    -   possible values

        -   error

        -   warn

        -   info (default)

        -   debug

-   -h, --help:

    -   prints help

Formats specific options described below in the corresponding for each format sections (see Section 3.1 for DPP and Section 4.1 for iTunes format).

<span id="_Ref455418559" class="anchor"><span id="_Toc460259197" class="anchor"></span></span>Config.xml
--------------------------------------------------------------------------------------------------------

-   Config.xml is an input parameter for the utility (in convert mode)

-   Config.xml contains the following required data:

    -   Path to all external executables. May be used in both code and conversion.xml Template Parameters (see Section 2.5.1).

-   Config.xml contains the following optional data:

    -   Whether a silent conversion to format destination audio/video parameters should be performed if the input parameters don’t match.

        -   Conversion is allowed if not specified in config.xml explicitly.

        -   The user may want to disallow conversion in some special cases (for example, if video fps doesn’t match).

    -   Path to conversion.xml file.

        -   If not specified, then a default one distributed with the utility is used.

        -   If the user wants to change default transcoding logic as specified in conversion.xml distributed with the utility, it can either edit the default conversion.xml or create an alternative conversion.xml. In the latter case this option is needed.

### Example

&lt;?xml version="1.0" encoding="UTF-8"?&gt;

&lt;Config xmlns="http://config.imfutility.netflix.com"&gt;

&lt;!--

&lt;imp&gt;/home/media/Chimera25\_FTR\_C\_EN\_XG-NR\_20\_4K\_20150608\_OV&lt;/imp&gt;

&lt;cpl&gt;CPL\_38f1005f-e24d-4aaa-93a8-2a5676387b17.xml&lt;/cpl&gt;

&lt;workingDirectory&gt;/tmp/imf-conversion-output&lt;/workingDirectory&gt;

--&gt;

&lt;!--

Path to external executables.

--&gt;

&lt;externalTools&gt;

&lt;tool id="ffmpeg"&gt;ffmpeg&lt;/tool&gt;

&lt;tool id="ffprobe"&gt;ffprobe&lt;/tool&gt;

&lt;tool id="bmx"&gt;raw2bmx&lt;/tool&gt;

&lt;tool id="mxf2raw"&gt;mxf2raw&lt;/tool&gt;

&lt;tool id="x264"&gt;x264-10bit&lt;/tool&gt;

&lt;tool id="as-02-unwrap"&gt;as-02-unwrap&lt;/tool&gt;

&lt;!--&lt;tool id="ttml-to-stl"&gt;ttml-to-stl.jar&lt;/tool&gt;--&gt;

&lt;!--&lt;tool id="imf-validation"&gt;validation path&lt;/tool&gt;--&gt;

&lt;/externalTools&gt;

&lt;!--

Allows/disallows silent conversion to format destination parameters if the input doesn't match.

Conversion is allowed by default (if not specified here explicitly)

--&gt;

&lt;!--

&lt;conversionParameters&gt;

&lt;param name="bitDepth"&gt;yes&lt;/param&gt;

&lt;param name="frameRate"&gt;yes&lt;/param&gt;

&lt;param name="size"&gt;yes&lt;/param&gt;

&lt;param name="pixelFormat"&gt;yes&lt;/param&gt;

&lt;param name="bitsSample"&gt;yes&lt;/param&gt;

&lt;param name="sampleRate"&gt;yes&lt;/param&gt;

&lt;/conversionParameters&gt;

--&gt;

&lt;validateImf&gt;true&lt;/validateImf&gt;

&lt;cleanWorkingDir&gt;false&lt;/cleanWorkingDir&gt;

&lt;deleteTmpFilesOnExit&gt;true&lt;/deleteTmpFilesOnExit&gt;

&lt;deleteTmpFilesOnFail&gt;false&lt;/deleteTmpFilesOnFail&gt;

&lt;/Config&gt;

### Definition

-   /Config/{imp,cpl,workingDirectory}

    -   if set, they redefine corresponding command line options: --imp, --cpl, --working-dir

-   /Config/externalTools (required)

    -   Container of external tools list

-   /Config/externalTools/tool

    -   describes external tool executable file (with absolute path or from system PATH) that can be executed in a Conversion Operation by @id

    -   @id internal name of external tool that will be used in Conversion Operation as %{tool.&lt;@id&gt;}

-   /Config/conversionParameters

    -   contains media parameters that should be matched against destination parameters

    -   if not matched then conversion will be interrupted

    -   by default input parameters are not verified against destination parameters, just converting if possible

-   /Config/conversionParameters/param

    -   specify parameter that should be matched to destination parameter by @name

    -   @name contains parameter name and should be equal %{dest.&lt;paramName&gt;}

-   /Config/validateImf

    -   if set then input IMF package will be verified that it is a valid IMF package

    -   transcoding will be interrupted if IMF package is not valid

-   /Config/cleanWorkingDir

    -   if set to “true” then working directory will be wiped after transcoding done

-   /Config/deleteTmpFilesOnExit

    -   if set to “true” then temporary files will be deleted after transcoding successfully done

-   /Config/deleteTmpFilesOnFail

    -   if set to “true” then temporary files will be kept after transcoding failure done

<span id="_Ref460227302" class="anchor"><span id="_Ref460228126" class="anchor"><span id="_Toc460259198" class="anchor"></span></span></span>Conversion.xml 
------------------------------------------------------------------------------------------------------------------------------------------------------------

-   Convertion.xml contains a sequence of operations (Conversion Operations) to be executed for transcoding to each supported destination formats.

-   Conversion.xml is distributed with the utility. It’s possible to use an alternative conversion.xml (see Section 2.4).

### Media Information

-   Conversion Operation can require some media parameters that are absent in CPL but can be obtained from media files/assets directly.

-   Conversion configuration provides specific for video/audio /subtitles/data streams media info execution commands that will be executed before any conversion operation

    -   &lt;mediaInfoCommandVideo&gt;command to get media info for video stream&lt;/mediaInfoCommandVideo&gt;

    -   &lt;mediaInfoCommandAudio&gt;command to get media info for audio stream&lt;mediaInfoCommandAudio&gt;

    -   &lt;mediaInfoCommandSubtitle&gt;
        command to get media info for data/subtitle streams
        &lt;/mediaInfoCommandSubtitle&gt;

    -   For all these configurations %{dynamic.mediaInfoInput} will contains input media source

-   Ancillary streams information can be get using generic media info execution configuration

    -   &lt;mediaInfoCommandOthers&gt;
        &lt;mediaInfoCommand name="data1"&gt; command to get media info for …&lt;/mediaInfoCommand&gt;
        &lt;/mediaInfoCommandOthers&gt;

### Template Parameters

-   Each Conversion Operation is actually a template for execution of an external program with some Template Parameters.

-   Each Template Parameter has the following form: %{*parameterContext.parameterName}*

-   Template parameters are replaced in the code with real values according to the {parameterContext}:

    -   “tool” context:

        -   Defines an external tool to be used for conversion.

        -   Can be used in any Conversion Operation.

        -   {parameterName} must be equal to one of the &lt;tool&gt;’s id attributes from the &lt;externalTools&gt; section in config.xml (see Section 2.4)

        -   The actual Template Parameter value is equal to the value of the corresponding &lt;tool&gt; in config.xml

    -   “tmp” context:

        -   Defines some temporary parameters to be used during conversion (for example, tmp files)

        -   Can be used in any Conversion Operation.

        -   The list of all tmp context values is specified in conversion.xml for each format in the following form: &lt;param id=”ID”&gt;value&lt;/param&gt;

        -   {parameterName} must be equal to one of the tmp &lt;param&gt;’s id attributes specified for the format in conversion.xml.

        -   The actual Template Parameter value is equal to the value of the corresponding &lt;param&gt; in conversion.xml

    -   “dest” context:

        -   Defines parameters specific for output media

        -   Can be used in any Conversion Operation

        -   The list of all destination context parameters (//defaultDestContext and/or //destContexts/destContext) is specified in conversion.xml for each format in the following form: &lt;param name=”PARAM\_NAME”&gt;value&lt;/param&gt;

    -   “dynamic” context:

        -   Defines parameters specific for the input CPL and essences in general (not for each segment)

        -   Can be used in any Conversion Operation.

        -   The list of parameters is calculated in the code for the input CPL in a key:value form.

        -   {parameterName} must be equal to the parameter key.

        -   The actual Template Parameter value is equal to the calculated dynamic parameter value

        -   Can be calculated in conversion.xml directly like variable and supports the following operations represented by attributes

            -   concat

                -   boolean

                -   if true then append string value to parameter value

            -   deleteOnExit

                -   boolean

                -   affected only when value represent a file

            -   concatWhitespace

                -   boolean

                -   affected only at concat option

                -   concat value with trimmed white spaces

            -   add

                -   integer

                -   increments value to “add” value

    -   “seq” context:

        -   Defines parameters specific for each sequence of the input CPL

        -   Can be used in sequence-specific Conversion Operations only

        -   The list of parameters is calculated in the code for the sequence the Conversion Operation is executed for

        -   Supported parameters:

            -   uuid

            -   num

            -   type

            -   language

            -   channels\_num

    -   “segm” context:

        -   Defines parameters specific for each segment of the input CPL

        -   Can be used in segment-specific Conversion Operations only

        -   The list of parameters is calculated in the code for the segment the Conversion Operation is executed for

        -   Supported parameters:

            -   uuid

            -   num

    -   “resource” context:

        -   Defines parameters specific for each resource of segment of the input CPL

        -   Can be used in segment-specific Conversion Operations only

        -   The list of parameters is calculated in the code for the segment the Conversion Operation is executed for

        -   Supported parameters:

            -   num

            -   uuid

            -   trackFileId

            -   essenceDescId

            -   essence

            -   editRate

            -   repeatCount

            -   repeat

            -   startTimeTC

            -   startTimeEU

            -   startTimeMS

            -   endTimeTC

            -   endTimeEU

            -   endTimeMS

            -   durationTC

            -   durationEU

            -   durationMS

            -   offsetMS

            -   startTimeFrameEU

            -   durationFrameEU

            -   channels\_num

            -   bits\_per\_sample

            -   sample\_rate

            -   channels\_layout

            -   soundfield\_group\_id

            -   width

            -   height

            -   bit\_depth

            -   pixel\_format

            -   frame\_rate

            -   lang

### Conversion Operation Execution Modes

-   Relation between input and output of each Conversion Operation in a sequence:

    -   Input/output is provided through Template Parameters (usually some files) from either “dynamic” or “tmp” contexts (see Section 2.5.2)

        -   Default mode

    -   Input/output is redirected to stdin/stdout and organized in a pipeline.

        -   A sequence of commands participating in the pipeline must be wrapped in a &lt;pipe&gt; tag.

        -   In a simplest case, the output of the first Conversion Operation goes to a pipe and becomes an input for the second Conversion Operation:

> <img src="media/image6.png" width="51" height="189" />

-   It’s possible that the first operation in the pipeline consists of a sequence of sub-operations, so that the output of each sub-operation for the sequence is redirected to the input of the second operation in the pipeline. A sequence of sub-operations must be wrapped in a &lt;cycle&gt; tag in this case.

> <img src="media/image7.png" width="56" height="208" /> <img src="media/image8.png" width="57" height="208" /> <img src="media/image9.png" width="56" height="208" />

-   How many times each Conversion Operation should be executed.

    -   Once (default behavior): &lt;execOnce&gt;

    -   In a cycle for each sequence: &lt;execEachSequence&gt;

        -   Sequence type must be specified (audio, video, subtitles).

        -   “seq” context template parameters can be used (see Section 2.5.1)

    -   In a cycle for each segment: &lt;execEachSegment&gt;

        -   “segm” context template parameters can be used (see Section 2.5.1)

### For, If and Conditional Types 

-   All Conversion Operation (except “for” and “if”) and dynamic parameters have “if” and “unless” boolean attributes to manipulate execution sequence, if “if” is set true or “unless” set false then Conversion Operation will be executed

&lt;execOnce name="muxing\_mov" if="%{dynamic.hasAudioAndVideo}"&gt;

%{tool.ffmpeg} -i %{tmp.videoEncoded} -i %{dynamic.mainAudio}

-c:v copy -c:a copy

%{dynamic.destSource}

&lt;/execOnce&gt;

-   To calculate dynamic parameters in conversion.xml “for” Conversion Operation can be used

    -   “for” can contains only dynamic parameters, “execOnce” and nested “for” elements

    -   Can be used only in &lt;formatConfiguration&gt; element

&lt;for iterator="i" to="%{dynamic.testCounter}"&gt;

&lt;dynamicParameter name="accum" concat="true" concatWhitespace="true"&gt;

Parameter value = %{dynamic.test%{i}}

&lt;/dynamicParameter&gt;

&lt;/for&gt;

-   “if” Conversion Operation can be used as usual conditional block (“else” branch not supported)

    -   Can be used only in &lt;formatConfiguration&gt; element

&lt;if test="%{dynamic.hasAudio}"&gt;

&lt;execOnce name="print\_message"&gt;

%{tool.echo} "Media file has audio stream."

&lt;/execOnce&gt;

&lt;/if&gt;

### Conversion of video/audio input parameters to format destination ones. 

-   Input config.xml contains information whether each source audio/video parameter (such as fps, pixel format, etc.) can be converted to a destination format if it doesn’t match (see Section 2.3)

-   Conversion.xml contains destination audio/video parameter values

-   For each parameter which is not allowed to be silently converted, IMF Utility business logic compares source parameter value (calculated from CPL) and the destination one (as specified in configuration.xml)

-   If they are not equal and conversion is not allowed, then utility reports and error and transformation job is aborted.

### Example

&lt;?xml version="1.0" encoding="UTF-8"?&gt;

&lt;conversion xmlns="http://conversion.imfutility.netflix.com"&gt;

&lt;imfValidation&gt;

%{dynamic.validateTool} &lt;command line&gt;...

&lt;/imfValidation&gt;

&lt;formats&gt;

&lt;format name="test"&gt;

&lt;tmpContext&gt;

&lt;param id="videoEncoded" deleteOnExit="true"&gt;output.mov&lt;/param&gt;

&lt;/tmpContext&gt;

&lt;defaultDestContext name="default"&gt;

&lt;!-- audio params --&gt;

&lt;param name="sampleRate"&gt;48000&lt;/param&gt;

&lt;param name="bitsSample"&gt;24&lt;/param&gt;

&lt;/defaultDestContext&gt;

&lt;destContexts&gt;

&lt;destContext name="hd1080i2997"&gt;

&lt;param name="width"&gt;1920&lt;/param&gt;

&lt;param name="height"&gt;1080&lt;/param&gt;

&lt;param name="frameRate"&gt;30000/1001&lt;/param&gt;

&lt;param name="interlaced"&gt;true&lt;/param&gt;

&lt;param name="aspectRatio"&gt;16/9&lt;/param&gt;

&lt;/destContext&gt;

&lt;/destContexts&gt;

&lt;mediaInfoCommandVideo&gt;

%{tool.ffprobe} &lt;command line&gt;...

&lt;/mediaInfoCommandVideo&gt;

&lt;mediaInfoCommandAudio&gt;

%{tool.ffprobe} &lt;command line&gt;...

&lt;/mediaInfoCommandAudio&gt;

&lt;mediaInfoCommandSubtitle&gt;

%{tool.ffprobe} &lt;command line&gt;...

&lt;/mediaInfoCommandSubtitle&gt;

&lt;mediaInfoCommandOthers&gt;

&lt;mediaInfoCommand name="trailer"&gt;

%{tool.ffprobe} &lt;command line&gt;...

&lt;/mediaInfoCommand&gt;

&lt;/mediaInfoCommandOthers&gt;

&lt;formatConfigurations&gt;

&lt;formatConfiguration name="main"&gt;

&lt;if test="%{dynamic.hasVideo}"&gt;

&lt;execEachSequence type="video" name="encodeVideo"&gt;

&lt;pipe&gt;

&lt;cycle&gt;

&lt;execOnce name="generate\_black\_frame"&gt;

%{tool.ffmpeg} &lt;command line&gt;...

&lt;/execOnce&gt;

&lt;execEachSegment name="decode\_video"&gt;

&lt;execOnce name="decode\_video"&gt;

%{tool.ffmpeg} -y

-ss %{resource.startTimeTC}

-t %{resource.durationTC}

-i %{resource.essence}

-map 0:0 -an

-vf scale=%{dest.width}:%{dest.height},fps=%{dest.frameRate}

-pix\_fmt yuv422p16le

-f rawvideo

-

&lt;/execOnce&gt;

&lt;/execEachSegment&gt;

&lt;execOnce name="generate\_black\_frame"&gt;

%{tool.ffmpeg} &lt;command line&gt;...

&lt;/execOnce&gt;

&lt;/cycle&gt;

&lt;execOnce name="encode\_video" unless="%{dynamic.isOSX}"&gt;

%{tool.ffmpeg} &lt;command line&gt;...

&lt;/execOnce&gt;

&lt;execOnce name="encode\_video" if="%{dynamic.isOSX}"&gt;

%{tool.prenc} &lt;command line&gt;...

&lt;/execOnce&gt;

&lt;/pipe&gt;

&lt;/execEachSequence&gt;

&lt;/if&gt;

&lt;execOnce name="muxing\_mov" if="%{dynamic.hasVideo}"&gt;

%{tool.ffmpeg} -i %{tmp.videoEncoded}

-c:v copy

%{dynamic.destSource}

&lt;/execOnce&gt;

&lt;!-- Subtitle processing --&gt;

&lt;for iterator="i" from="0" count="%{dynamic.ttmlCount}"&gt;

&lt;dynamicParameter name="itt-%{i}" deleteOnExit="true"&gt;

itt-%{i}.itt

&lt;/dynamicParameter&gt;

&lt;dynamicParameter name="ttmlToIttParams"&gt;

-t %{dynamic.ttml-%{i}} -o %{dynamic.itt-%{i}}

&lt;/dynamicParameter&gt;

&lt;execOnce name="convert\_ttml\_to\_itt"&gt;

%{dynamic.ttml-to-itt} %{dynamic.ttmlToIttParams}

&lt;/execOnce&gt;

&lt;/for&gt;

&lt;/formatConfiguration&gt;

&lt;/formatConfigurations&gt;

&lt;/format&gt;

&lt;/formats&gt;

&lt;/conversion&gt;

### Definition

Conversion.xml example is described transcoding video only with subtitles conversion. Below provided explanation of major Conversion Operations and configurations (XPath notation will be used to unify element representation):

-   //defaultDestContext describes audio destination options

-   //destContext/@name\[. = "hd1080i2997"\] provides video destination options with named configuration that can be used in code to find destination video options

-   //if/@test\[. = "%{dynamic.hasVideo}"\] executes if %{dynamic.hasVideo} dynamic variable has boolean “true” value

-   next major block where video conversion is processed can be described in the pseudo code for better understanding

// calls when data written to stdin from stdout another process

read\_data\_from\_stdin\_callback {

encode video data

write to output file

}

for seq in cplSequences\[@type = “video”\] {

run encode\_video if isOSX %{tool.prenc} else %{tool.ffmpeg}

register read\_data\_from\_stdin\_callback

run generate\_black\_frame to write black frame data to stdout

for segm in seq.segments\[\] {

// decode resource

run decode\_video with

inputFileName:%{resource.essence}

startTimeCode:%{resource.startTimeTC}

durationTimeCode:%{resource.durationTC}

write decoded data to stdout

}

run generate\_black\_frame to write black frame data to stdout

}

-   after video transcoding tmp output file exists

-   mux tmp output file video stream to destination media output file name

-   when video processing done, executed subtitles conversion in “for” loop

    -   “for” body will be executed %{dynamic.ttmlCount} times

Program Language
----------------

-   IMF Utility business logic language: Java.

-   C/C++ or any other language may be used for external utilities, such as FFmpeg encoder wrappers.

XML Schema and Referenced XML files
-----------------------------------

All pointed XML and them XML Schema files are located in source code and can be used to get detailed information about corresponding XML document.

DPP Architecture
================

The section defines architecture of IMF Utility specific to DPP format.

<span id="_Ref455418021" class="anchor"><span id="_Toc460259202" class="anchor"></span></span>User Input
--------------------------------------------------------------------------------------------------------

DPP specific options

-   -m, --mode &lt;string&gt; \[mode\_options\]:

    -   An operation to be executed for the format.

    -   Possible values:

        -   convert

            -   performs transcoding to DPP format

        -   metadata

            -   generates an empty metadata.xml to be filled by the user. The metadata.xml is a template for DPP metadata (Section 3.4). Empty metadata values will not be inserted

        -   audiomap

            -   generates a default audiomap.xml (Section 3.5)

    -   If not specified, then “convert” is assumed

-   “convert” mode options:

    -   --metadata &lt;string&gt;:

        -   metadata.xml location

    -   --audiomap &lt;string&gt;:

        -   audiomap.xml location

    -   –o, --output &lt;string&gt;:

        -   output file name without .mxf extension

-   “metadata” mode options:

    -   –o, --output &lt;string&gt;:

        -   output metadata.xml location

-   “audiomap” mode options:

    -   –o, --output &lt;string&gt;:

        -   output audiomap.xml location

External Tools
--------------

-   Netflix Photon

    -   <https://github.com/Netflix/photon>

    -   will be used for verification of IMF packages

    -   most probably we will have to write a wrapper and call it as an external program

    -   the wrapper source code and build instructions will be distributed

-   asdcplib-as02

    -   <https://github.com/DSRCorporation/asdcplib-as02>

    -   fork of CineCert [asdcplib](http://www.cinecert.com/asdcplib/)

    -   will be used for extracting TTML from MXF

    -   will distribute the source code and build instructions

-   FFmpeg

    -   <https://www.ffmpeg.org/>

    -   will be used as a main transcoder tool

    -   will be called as an external program

    -   ffmpeg will not be redistributed, but build instructions for each platform will be provided

-   BMXLib

    -   <https://sourceforge.net/p/bmxlib/home/Home/>

    -   will be used for conversion to DPP (AS-11) format

    -   will be called as an external program

    -   BMXLib will not be redistributed, but build instructions for each platform will be provided

-   videolan x264 encoder

    -   <http://www.videolan.org/developers/x264.html>

    -   will be used as encoder to x264 (AVC Intra 100)

    -   will be called as an external program

    -   x264 will not be redistributed, but build instructions for each platform will be provided

Workflow
--------

-   The DDP workflow follows a common IMF processing workflow as defined in Section 2.2.

-   DDP-specific business logic:

    -   IMF utility processes input metadata.xml and generates a text file with metadata which is passed to BMXLib

Metadata.xml
------------

metadata.xml file represents minimum metadata set of DPP metadata and should be filled by user according to [Minimum Metadata Set](http://www.amwa.tv/downloads/specifications/DPP_MMS_TechMetadata_V1.1_2013-10-08.xls) specification. This metadata will be muxed to resulting MXF file.

Audiomap.xml
------------

audiomap.xml defines EBU audio layout required by DPP audio specification. User can set custom audio layout with custom channel mapping or IMF Utility will guess about audio layout basis on information from a CPL.

### Example

&lt;?xml version="1.0" encoding="UTF-8" standalone="yes"?&gt;

&lt;AudioMap xmlns="http://audiomap.dpp.imfutility.netflix.com"&gt;

&lt;EBUTrack&gt;

&lt;Number&gt;1&lt;/Number&gt;

&lt;CPLVirtualTrackId&gt;urn:uuid:850bd841-5c4a-4b02-b853-5ce1afbb3629&lt;/CPLVirtualTrackId&gt;

&lt;CPLVirtualTrackChannel&gt;1&lt;/CPLVirtualTrackChannel&gt;

&lt;/EBUTrack&gt;

&lt;EBUTrack&gt;

&lt;Number&gt;2&lt;/Number&gt;

&lt;CPLVirtualTrackId&gt;urn:uuid:850bd841-5c4a-4b02-b853-5ce1afbb3629&lt;/CPLVirtualTrackId&gt;

&lt;CPLVirtualTrackChannel&gt;2&lt;/CPLVirtualTrackChannel&gt;

&lt;/EBUTrack&gt;

&lt;EBUTrack&gt;

&lt;Number&gt;3&lt;/Number&gt;

&lt;/EBUTrack&gt;

&lt;EBUTrack&gt;

&lt;Number&gt;4&lt;/Number&gt;

&lt;/EBUTrack&gt;

&lt;/AudioMap&gt;

### Definition

The audiomap example defined above represents audio track allocation R48: 2a option:

-   4 EBU tracks

-   1 and 2 tracks are mapped to real virtual track with corresponding channels

-   3 and 4 tracks contain silence data

iTunes Architecture
===================

The section defines architecture of IMF Utility specific to iTunes format.

<span id="_Ref455418113" class="anchor"><span id="_Toc460259206" class="anchor"></span></span>User Input
--------------------------------------------------------------------------------------------------------

iTunes specific options:

-   -m, --mode &lt;string&gt; \[mode\_options\]:

    -   An operation to be executed for the format.

    -   Possible values:

        -   convert

            -   performs transcoding to iTunes package format

        -   metadata

            -   generates an partially filled iTunes package metadata.xml to be filled completely by the user

        -   chapters

            -   generates a default chapters.xml (Section 4.5)

        -   audiomap

            -   generates a default audiomap.xml (Section 4.6)

    -   If not specified, then “convert” is assumed

-   “convert” mode options:

    -   --vendor-id &lt;string&gt;:

        -   vendor identifier

        -   can only contain alphanumeric characters, must be at least six ASCII characters in length, and can contain underscores (“\_”)

        -   mandatory

    -   --metadata &lt;string&gt;:

        -   metadata.xml location

        -   Optional. If not set then a basic metadata.xml will be generated

        -   metadata.xml of target iTunes package can be incomplete because some mandatory elements can be empty. For example: preview (trailer) and artwork (poster) assets can be not set. It should be filled manually.

    -   –p, --package-type &lt;string&gt;:

        -   a destination iTunes package type: film or tv. Latest versions (5.2) of specifications are supported

        -   optional, default value is “film”

    -   –f, --format &lt;string&gt;:

        -   destination encoded video format

        -   Optional. If not set then it will be calculated automatically based on the source video information, package type and according to iTunes source profiles

        -   supported formats can be found in Section 4.4

    -   --trailer &lt;string&gt;:

        -   trailer asset location

        -   processed only for “film” package type

        -   Optional. If set then must be a MOV container

    -   --poster &lt;string&gt;:

        -   poster asset location

        -   Optional If set then must be a JPG file

    -   --chapters &lt;string&gt;:

        -   chapters.xml location

        -   processed only for “film” package type

        -   Optional

    -   --cc &lt;string&gt;:

        -   a path to external closed captions

        -   only SCC captions are supported according to iTunes Asset Guide

    -   –sub &lt;string&gt; &lt;string&gt; &lt;string&gt; ….

        -   a paths to external subtitles

        -   processed only for “film” package type

        -   input files must have one of extensions: xml, ttml, itt

        -   maximum 13 files (iTunes supported only 13 languages, one file for one language)

        -   if not set, then only CPL TTML will be processed. Otherwise only the specified TTML will be converted to ITT

    -   --fallback-locale &lt;string&gt;:

        -   main locale for iTunes package

        -   must fit pattern xx, xx\_XX (or xx-XX)

        -   Optional, will be used if CPL or metadata locale is not set

    -   --audiomap &lt;string&gt;:

        -   audiomap.xml location

        -   audiomap.xml defines iTunes audio configuration to use and contains audio stream mapping for the configuration

        -   Optional. If not set, then audio configuration will be chosen according to input audio. Only the mainAudio will be used. Option 3 and Option 6 only are considered as candidates

-   “metadata” mode options:

    -   –p, --package-type &lt;string&gt;:

        -   a destination iTunes package type: film or tv. Latest versions (5.2) of specifications are supported

        -   optional, default value is “film”

    -   –o, --output &lt;string&gt;:

        -   output metadata.xml location according to package type

-   “chapters” mode options:

    -   –o, --output &lt;string&gt;:

        -   output chapters.xml location

-   “audiomap” mode options:

    -   –o, --output &lt;string&gt;:

        -   output audiomap.xml location

External Tools
--------------

-   Netflix Photon

    -   <https://github.com/Netflix/photon>

    -   will be used for verification of IMF packages

    -   the wrapper source code and build instructions will distributed

-   asdcplib-as02

    -   <https://github.com/DSRCorporation/asdcplib-as02>

    -   fork of CineCert [asdcplib](http://www.cinecert.com/asdcplib/)

    -   will be used for extracting TTML from MXF

    -   will distribute the source code and build instructions

-   FFmpeg

    -   <https://www.ffmpeg.org/>

    -   will be used as a main transcoder tool

    -   will be used as a ProRes encoder on Linux and Windows

    -   will be called as an external program

    -   ffmpeg will not be redistributed, but will provide build instructions for each platform

-   Netflix ProRes Encoder

    -   <https://github.com/DSRCorporation/prores-encoder-mac>

    -   will be used on OS X as a ProRes encoder tool instead FFmpeg on Linux and Windows

    -   will be called as an external program

    -   the source code and build instructions will be distributed

Workflow
--------

-   The iTunes workflow follows a common IMF processing workflow as defined in Section 2.2.

-   iTunes -specific business logic:

    -   IMF utility processes specific input parameters for iTunes package and does necessary checks of input parameters

    -   Creates iTunes package directory and put required content

        -   Only one dialect of the audio and subtitle languages is supported in iTunes package. But IMF package may contain multiple virtual streams for the same language.
            In this case Utility will report a warning and process only the first stream (audio/captions) for a language. All other audio/caption streams for the same language will be skipped.

    -   Locale choosing:

        -   if only metadata or only audiomap (main audio locale) is set then locale is used from the one for all assets (excepts subtitles and cc) locales and metadata locales

        -   if metadata and audiomap (main audio locale) is set and locales don’t match warning is produced about metadata locale and main source locale

        -   otherwise default locale is get from main audio essence descriptor or from locale list of CPL else default locale (en-US) that can be overwritten by fallback locale

    -   If metadata.xml was set then it will be copied and updated/created existing/missing elements. Otherwise basic metadata.xml will be generated. Manual fixing of generated metadata.xml may be required.

    -   Audiomap.xml is used to define an audio channel assignment and mapping of source tracks/channels to the output ones. If no audiomap.xml is provided – then channel assignment will be guessed from the input tracks layout.

    -   Add a black frame at the beginning and at the end of each video with corresponding audio silence data.

<span id="_Ref455421788" class="anchor"><span id="_Ref455501097" class="anchor"><span id="_Toc460259209" class="anchor"></span></span></span>Video Format List
--------------------------------------------------------------------------------------------------------------------------------------------------------------

We always encode to Apple ProRes 422 (HQ profile).

| **Format**                 | **Profile**  | **Package Type** | **Frame size**                                      | **fps** | **Interlaced/Progressive** |
|----------------------------|--------------|------------------|-----------------------------------------------------|---------|----------------------------|
| hd1080p30                  | HD           | Film and TV      | 1920x1080                                           | 30      | progressive                |
| hd1080i2997                |              |                  |                                                     | 29.97   | interlaced                 |
| hd1080p2997                |              |                  |                                                     |         | progressive                |
| hd1080p25                  |              |                  |                                                     | 25      | progressive                |
| hd1080p24                  |              |                  |                                                     | 24      | progressive                |
| hd1080i23976               |              |                  |                                                     | 23.976  | interlaced                 |
| hd1080p23976               |              |                  |                                                     |         | progressive                |
| hd720p30                   |              | TV               | 1280x720                                            | 30      | progressive                |
| hd720i2997                 |              |                  |                                                     | 29.97   | interlaced                 |
| hd720p2997                 |              |                  |                                                     |         | progressive                |
| hd720p25                   |              |                  |                                                     | 25      | progressive                |
| hd720p24                   |              |                  |                                                     | 24      | progressive                |
| hd720i23976                |              |                  |                                                     | 23.976  | interlaced                 |
| hd720p23976                |              |                  |                                                     |         | progressive                |
| sdtvntsc480i2997           | SD TV NTSC   |                  | 640x480                                             | 29.97   | interlaced                 |
| sdtvntsc480p2997           |              |                  |                                                     |         | progressive                |
| sdtvntsc480p24             |              |                  |                                                     | 24      | progressive                |
| sdtvntsc480p23976          |              |                  |                                                     | 23.976  | progressive                |
| sdtvpal576p25              | SD TV PAL    |                  | 720x576                                             | 25      | progressive                |
| sdtvpal576p24              |              |                  |                                                     | 24      | progressive                |
| sdtvpal576p23976           |              |                  |                                                     | 23.976  | progressive                |
| sdfilmntsc480i2997\_16\_9  | SD Film NTSC | Film             | 720x480 encoded pixels; for display 853x480 (16:9)  | 29.97   | interlaced                 |
| sdfilmntsc480p2997\_16\_9  |              |                  |                                                     |         | progressive                |
| sdfilmntsc480p24\_16\_9    |              |                  |                                                     | 24      | progressive                |
| sdfilmntsc480p23976\_16\_9 |              |                  |                                                     | 23.976  | progressive                |
| sdfilmntsc480i2997\_4\_3   |              |                  | 720x480 encoded pixels; for display 640x480 (4:3)   | 29.97   | interlaced                 |
| sdfilmntsc480p2997\_4\_3   |              |                  |                                                     |         | progressive                |
| sdfilmntsc480p24\_4\_3     |              |                  |                                                     | 24      | progressive                |
| sdfilmntsc480p23976\_4\_3  |              |                  |                                                     | 23.976  | progressive                |
| sdfilmpal576p25\_16\_9     | SD Film PAL  |                  | 720x576 encoded pixels; for display 1024x576 (16:9) | 25      | progressive                |
| sdfilmpal576p24\_16\_9     |              |                  |                                                     | 24      | progressive                |
| sdfilmpal576p23976\_16\_9  |              |                  |                                                     | 23.976  | progressive                |
| sdfilmpal576p25\_4\_3      |              |                  | 720x576 encoded pixels; for display 768x576 (4:3)   | 25      | progressive                |
| sdfilmpal576p24\_4\_3      |              |                  |                                                     | 24      | progressive                |
| sdfilmpal576p23976\_4\_3   |              |                  |                                                     | 23.976  | progressive                |

<span id="_Ref455490985" class="anchor"><span id="_Toc460259210" class="anchor"><span id="_Ref460602532" class="anchor"></span></span></span>Chapters.xml 
----------------------------------------------------------------------------------------------------------------------------------------------------------

### Example

&lt;?xml version="1.0" encoding="UTF-8"?&gt;

&lt;input\_chapters basedir="../../chapters" xmlns="http://netflix.com/imf/itunes/chapters"&gt;

&lt;timecode\_format&gt;24/999 1000/nonDrop&lt;/timecode\_format&gt;

&lt;input\_chapter&gt;

&lt;start\_time&gt;00:00:00:00&lt;/start\_time&gt;

&lt;title locale="en-US"&gt;Chapter 1&lt;/title&gt;

&lt;file\_name&gt;chapter01.jpg&lt;/file\_name&gt;

&lt;/input\_chapter&gt;

&lt;input\_chapter&gt;

&lt;start\_time&gt;00:00:00:10&lt;/start\_time&gt;

&lt;title locale="en-US"&gt;Chapter 2&lt;/title&gt;

&lt;file\_name&gt;chapter02.jpg&lt;/file\_name&gt;

&lt;/input\_chapter&gt;

&lt;/input\_chapters&gt;

### Definition

-   Basedir attribute represents directory path where chapter files will be located

-   timecode\_format contains time code format that used to describe chapter start time

-   Each chapter should contain

    -   start\_time – chapter start time and format according to the timecode format of metadata.xml video asset

    -   title – chapter title in corresponding locale

    -   file\_name – chapter file name in the following format: chapterXX.jpg, where XX – \[01: 99\]

-   Chapters should be provided in chapter order: 01, 02, …, 99

<span id="_Ref455495501" class="anchor"><span id="_Toc460259211" class="anchor"></span></span>Audiomap.xml
----------------------------------------------------------------------------------------------------------

### Example

&lt;?xml version="1.0" encoding="UTF-8"?&gt;

&lt;audiomap xmlns="http://netflix.com/imf/itunes/audiomap"&gt;

&lt;mainAudio locale="de-DE" name="main-audio.mov"&gt;

&lt;Option6/&gt;

&lt;/mainAudio&gt;

&lt;alternativeAudio locale="ja" name="audio\_JA.mov"&gt;

&lt;Option6&gt;

&lt;Track1&gt;

&lt;L&gt;

&lt;CPLVirtualTrackId&gt;urn:uuid:850bd841-5c4a-4b02-b853-5ce1afbb3629&lt;/CPLVirtualTrackId&gt;

&lt;CPLVirtualTrackChannel&gt;1&lt;/CPLVirtualTrackChannel&gt;

&lt;/L&gt;

&lt;R&gt;

&lt;CPLVirtualTrackId&gt;urn:uuid:850bd841-5c4a-4b02-b853-5ce1afbb3629&lt;/CPLVirtualTrackId&gt;

&lt;CPLVirtualTrackChannel&gt;2&lt;/CPLVirtualTrackChannel&gt;

&lt;/R&gt;

&lt;/Track1&gt;

&lt;/Option6&gt;

&lt;/alternativeAudio&gt;

&lt;/audiomap&gt;

### Definition

-   <span id="_Ref455506494" class="anchor"></span>mainAudio describes film’s audio and it’s mandatory

-   alternativeAudio describes additional audio files for a film for different languages

    -   optional;

    -   a number of alternativeAudio items depends on supported languages (one file per language)

-   Options and channel elements are defined according to iTunes audio channel assignment as defined in Requirements and iTunes Video and Audio Asset Guide 5.2.
    The only exception is that we don’t support 1B, 1C and 1D audio channel assignments because

    -   FFmpeg supports only 1A channel layout for LPCM codec (it always assumes Option 1a for 5.1 LPCM, and there is no way to change the channel assignment for 5.1).

    -   iTunes specification assumes one of 1A, 1B, 1C or 1D options, so it looks like it’s sufficient to support only one of them (we’re going to support 1A as it works correctly with FFmpeg).

-   If Option element is empty, then input channels from each subsequent virtual audio track defined by CPL will be matched to corresponding output Option channels.


